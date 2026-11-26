---
id: phase-4-week-12-section-12-method-level-security
aliases: []
tags:
- spring-security
- method-security
- preauthorize
- postauthorize
- prefilter
- postfilter
- spel
- aop-proxy
- phase-4
---

# Section 12: Method-Level Security & Domain Collection Filtering

## 1. Beyond URL Perimeters: Defense-in-Depth & Non-Web Applications

URL-level security (`requestMatchers()`) inside `SecurityFilterChain` only guards HTTP servlet entrypoints. Enterprise systems require **Method-Level Security** for two critical architectural reasons:

1. **Multi-Layer Defense-in-Depth:** Even if a URL rule is misconfigured or accidentally opened to `.authenticated()`, placing security rules directly on Controller, Service, or Repository methods guarantees that business logic cannot be invoked without proper authorization.
2. **Non-Web & Asynchronous Workloads:** Desktop clients, CLI batch runners, `@Scheduled` jobs, and Kafka/RabbitMQ message consumers do not traverse `FilterChainProxy` or `DispatcherServlet`. Method-level security enforces authorization uniformly regardless of how a Spring bean is invoked.

Spring Security implements method-level security via **Spring AOP Dynamic Proxies** wrapping target beans:

```mermaid
flowchart TD
    CALLER["Caller (REST Controller / Kafka Listener / Scheduler / Desktop UI)"] --> PROXY["Spring AOP Method Security Proxy"]
    PROXY --> PRE_AUTH["1. AuthorizationManagerBeforeMethodInterceptor<br/>(@PreAuthorize / @Secured / @RolesAllowed)"]
    PRE_AUTH -->|"Denied"| EX1["Throw AccessDeniedException -> 403 Forbidden"]
    PRE_AUTH -->|"Allowed"| PRE_FLT["2. PreFilterAuthorizationMethodInterceptor<br/>(@PreFilter: strips unauthorized items from input List)"]
    PRE_FLT --> TARGET["3. Target Method Body Executes<br/>(Service / Repository / Controller)"]
    TARGET --> POST_AUTH["4. AuthorizationManagerAfterMethodInterceptor<br/>(@PostAuthorize: evaluates returnObject)"]
    POST_AUTH -->|"Denied"| EX2["Throw AccessDeniedException -> 403 Forbidden"]
    POST_AUTH -->|"Allowed"| POST_FLT["5. PostFilterAuthorizationMethodInterceptor<br/>(@PostFilter: strips unauthorized items from return List)"]
    POST_FLT --> RET["Return Authorized Result"]
```

---

## 2. Enabling Method Security (`@EnableMethodSecurity`)

Activate method-level security by placing `@EnableMethodSecurity` on your `@SpringBootApplication` class or a `@Configuration` class:

```java
package com.eazybytes;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;

@SpringBootApplication
@EnableWebSecurity
@EnableMethodSecurity(jsr250Enabled = true, securedEnabled = true)
public class EazyBankBackendApplication {

    public static void main(String[] args) {
        SpringApplication.run(EazyBankBackendApplication.class, args);
    }
}
```

### 2.1 `@EnableMethodSecurity` Configuration Attributes

| Attribute | Default | Annotations Activated | Notes |
| :--- | :--- | :--- | :--- |
| **`prePostEnabled`** | `true` | `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter` | Full SpEL expression support; recommended modern standard. |
| **`securedEnabled`** | `false` | `@Secured` | Legacy Spring annotation; no SpEL; requires explicit `ROLE_` prefix. |
| **`jsr250Enabled`** | `false` | `@RolesAllowed`, `@PermitAll`, `@DenyAll` | Portable Jakarta EE (JSR-250) standard; no SpEL. |

---

## 3. Two Method Security Paradigms

Spring Security divides method-level authorization into two distinct paradigms:

1. **Invocation Authorization (`@PreAuthorize`, `@PostAuthorize`):** Decides *whether* a method is permitted to execute or *whether* its return value may be delivered to the caller. Failure throws `AccessDeniedException` (`403 Forbidden`).
2. **Filtering Authorization (`@PreFilter`, `@PostFilter`):** Allows the method to execute, but selectively removes unauthorized elements from **input collections** or **returned collections** using SpEL's `filterObject`.

---

## 4. Invocation Authorization: `@PreAuthorize` vs. `@PostAuthorize`

### 4.1 `@PreAuthorize` — Pre-Invocation Guard

Handled internally by `AuthorizationManagerBeforeMethodInterceptor.preAuthorize()`. The SpEL expression is evaluated **before** the target method body runs. If the expression evaluates to `false`, the method body (and any database queries inside it) **never executes**.

To demonstrate method-level enforcement independently of URL rules, `/myLoans` is relaxed to `.authenticated()` in `ProjectSecurityConfig` and `ProjectSecurityProdConfig`, shifting authorization down to `LoanRepository`:

```java
package com.eazybytes.repository;

import com.eazybytes.model.Loans;
import org.springframework.data.repository.CrudRepository;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface LoanRepository extends CrudRepository<Loans, Long> {

    @PreAuthorize("hasRole('USER')")
    List<Loans> findByCustomerIdOrderByStartDtDesc(long customerId);
}
```

#### Common `@PreAuthorize` SpEL Patterns
- **Role / Authority Checks:** `@PreAuthorize("hasRole('USER')")`, `@PreAuthorize("hasAnyRole('USER', 'ADMIN')")`, `@PreAuthorize("hasAuthority('VIEWLOANS')")`
- **Method Argument Binding (`#paramName`):** `@PreAuthorize("#username == authentication.principal.username")`
- **Compound Boolean Logic:** `@PreAuthorize("hasRole('ADMIN') or (#id == authentication.principal.id and #amount <= 50000)")`

### 4.2 `@PostAuthorize` — Post-Invocation Return Inspection

Handled internally by `AuthorizationManagerAfterMethodInterceptor.postAuthorize()`. The method executes **first**, and then the SpEL expression evaluates the result using the built-in variable `returnObject`:

```java
package com.eazybytes.controller;

import com.eazybytes.model.Loans;
import com.eazybytes.repository.LoanRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.access.prepost.PostAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequiredArgsConstructor
public class LoansController {

    private final LoanRepository loanRepository;

    @GetMapping("/myLoans")
    @PostAuthorize("hasRole('USER')")
    public List<Loans> getLoanDetails(@RequestParam long id) {
        List<Loans> loans = loanRepository.findByCustomerIdOrderByStartDtDesc(id);
        if (loans != null) {
            return loans;
        } else {
            return null;
        }
    }
}
```

You can also inspect properties of the returned object directly, e.g., `@PostAuthorize("returnObject.email == authentication.name")`.

!!! caution "Critical `@PostAuthorize` Architectural Warning"
    1. **Database Queries Still Execute:** When testing `@PostAuthorize("hasRole('ROOT')")` for a user lacking `ROLE_ROOT`, `loanRepository.findByCustomerIdOrderByStartDtDesc(id)` **still runs** against MySQL before `AuthorizationManagerAfterMethodInterceptor` throws `AccessDeniedException` (`403 Forbidden`).
    2. **Never Guard Non-Transactional Mutations with `@PostAuthorize`:** Any `INSERT`, `UPDATE`, or `DELETE` inside the method executes before the post-check fails. Always use `@PreAuthorize` for write operations and role-only checks to avoid wasted I/O and unintended side effects.

---

## 5. Collection Filtering: `@PreFilter` vs. `@PostFilter`

When a method accepts or returns a collection (`List`, `Set`, `Collection`, array), Spring Security can filter individual elements with SpEL's `filterObject` variable.

```mermaid
flowchart LR
    subgraph PreFilterFlow["@PreFilter('filterObject.contactName != Test')"]
        direction TB
        IN1["Input: [Contact('Test')]"] --> PF1["PreFilterAuthorizationMethodInterceptor"]
        PF1 -->|"Strips 'Test' BEFORE execution"| BODY1["saveContactInquiryDetails([])<br/>DB Write SKIPPED"]
        BODY1 --> OUT1["Response: 200 OK []"]
    end

    subgraph PostFilterFlow["@PostFilter('filterObject.contactName != Test')"]
        direction TB
        IN2["Input: [Contact('Test')]"] --> BODY2["saveContactInquiryDetails([Contact('Test')])<br/>Saved to DB!"]
        BODY2 --> PF2["PostFilterAuthorizationMethodInterceptor"]
        PF2 -->|"Strips 'Test' AFTER execution"| OUT2["Response: 200 OK []"]
    end
```

### 5.1 `@PreFilter` vs. `@PostFilter` in `ContactController.java`

To enable filtering on `/contact`, the endpoint accepts and returns a mutable `List<Contact>` (and extracts the first item using Java 21's `SequencedCollection.getFirst()`, or `contacts.get(0)` on earlier JDKs):

```java
package com.eazybytes.controller;

import com.eazybytes.model.Contact;
import com.eazybytes.repository.ContactRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.access.prepost.PostFilter;
import org.springframework.security.access.prepost.PreFilter;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import java.sql.Date;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

@RestController
@RequiredArgsConstructor
public class ContactController {

    private final ContactRepository contactRepository;

    @PostMapping("/contact")
    // @PreFilter("filterObject.contactName != 'Test'")
    @PostFilter("filterObject.contactName != 'Test'")
    public List<Contact> saveContactInquiryDetails(@RequestBody List<Contact> contacts) {
        List<Contact> returnContacts = new ArrayList<>();
        if (!contacts.isEmpty()) {
            Contact contact = contacts.getFirst(); // Java 21 SequencedCollection
            contact.setContactId(getServiceReqNumber());
            contact.setCreateDt(new Date(System.currentTimeMillis()));
            Contact savedContact = contactRepository.save(contact);
            returnContacts.add(savedContact);
        }
        return returnContacts;
    }

    public String getServiceReqNumber() {
        Random random = new Random();
        int ranNum = random.nextInt(999999999 - 9999) + 9999;
        return "SR" + ranNum;
    }
}
```

#### Key Behavioral Difference Observed During Testing
- **With `@PreFilter("filterObject.contactName != 'Test'")`:** Submitting a `Contact` named `"Test"` causes `PreFilterAuthorizationMethodInterceptor` to remove it *before* `saveContactInquiryDetails` runs. `contacts.isEmpty()` is `true`, **no row is inserted into MySQL**, and the client receives `200 OK` with `[]`.
- **With `@PostFilter("filterObject.contactName != 'Test'")`:** Submitting `"Test"` executes `saveContactInquiryDetails`, **persisting the row in MySQL**, and then `PostFilterAuthorizationMethodInterceptor` removes the saved item from `returnContacts`, returning `200 OK` with `[]`.

!!! warning "Collection Mutability & Multi-Parameter Rules"
    1. **Mutable Collections Required:** Spring Security filters collections in-place by invoking `Iterator.remove()` or `Collection.clear()`. Returning `List.of(...)`, `Collections.emptyList()`, or `Arrays.asList(...)` throws `UnsupportedOperationException`. Always return a mutable collection such as `new ArrayList<>()`.
    2. **Multiple Collection Arguments:** If a method accepts more than one collection parameter, specify which argument `@PreFilter` targets using `filterTarget`, e.g., `@PreFilter(value = "filterObject.amount > 0", filterTarget = "transfers")`.

### 5.2 Angular UI Integration (`contact.component.ts`)

Because `/contact` now returns `List<Contact>` instead of a single `Contact` object, the Angular UI stores the response into a `contacts` array and binds the element to `this.model` so the Service Request (`SR`) number displays only when a contact is not filtered out:

```typescript
saveMessage(contactForm: NgForm) {
  this.dashboardService.saveMessage(this.model).subscribe(
    responseData => {
      this.contacts = <any> responseData.body;
      this.contacts.forEach(function (this: ContactComponent, contact: Contact) {
        this.model = contact;
      }.bind(this));
      contactForm.resetForm();
    });
}
```

---

## 6. Complete Method Security Annotations Comparison

| Annotation | Interceptor Class | Timing | SpEL Support | Built-in Variables | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`@PreAuthorize`** | `AuthorizationManagerBeforeMethodInterceptor` | Before method | **Yes** | `authentication`, `#arg` | Role/authority checks and input argument guards (Recommended). |
| **`@PostAuthorize`** | `AuthorizationManagerAfterMethodInterceptor` | After method | **Yes** | `returnObject`, `authentication` | Ownership checks on fetched read-only entities. |
| **`@PreFilter`** | `PreFilterAuthorizationMethodInterceptor` | Before method | **Yes** | `filterObject` | Sanitizing/removing unauthorized items from input collections. |
| **`@PostFilter`** | `PostFilterAuthorizationMethodInterceptor` | After method | **Yes** | `filterObject` | Redacting unauthorized records from returned collections. |
| **`@Secured`** | `SecuredAuthorizationManager` | Before method | No | None | Legacy Spring role check (`@Secured("ROLE_ADMIN")`). |
| **`@RolesAllowed`** | `Jsr250AuthorizationManager` | Before method | No | None | Portable Jakarta EE role check (`@RolesAllowed("ADMIN")`). |
