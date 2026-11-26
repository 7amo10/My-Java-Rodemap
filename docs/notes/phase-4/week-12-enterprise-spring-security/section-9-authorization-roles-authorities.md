---
id: phase-4-week-12-section-9-authorization-roles-authorities
aliases: []
tags:
- spring-security
- authorization
- rbac
- authorities
- roles
- granted-authority
- access-denied
- phase-4
---

# Section 9: Granular Authorization — Authorities, Roles & RBAC Enforcement

## 1. Authentication vs. Authorization: The Two-Phase Security Gate

Authentication establishes **who** the caller is; **Authorization** determines **what** that verified principal is permitted to do. Even after `AuthenticationManager` populates `SecurityContextHolder` with an authenticated `Authentication` token, every protected endpoint remains gated by `AuthorizationFilter` at the end of the `SecurityFilterChain`.

```mermaid
flowchart LR
    REQ["Authenticated Request<br/>Principal: happy@example.com"] --> AUTHZ["AuthorizationFilter"]
    AUTHZ -->|"Consults"| AUTH_OBJ["SecurityContextHolder<br/>Collection&lt;GrantedAuthority&gt;"]
    AUTHZ -->|"Evaluates"| RULES["AuthorizationManager<br/>hasAuthority / hasRole / authenticated"]
    RULES -->|Match| CTRL["200 OK -> Controller Execution"]
    RULES -->|Mismatch| DENY["AccessDeniedException -> 403 Forbidden"]
```

### 1.1 Architectural Distinction: Authority vs. Role

Spring Security stores all permissions inside `Collection<? extends GrantedAuthority>` on `UserDetails` and `Authentication`. Internally, both authorities and roles are represented by `SimpleGrantedAuthority(String role)`. The distinction is purely semantic and convention-driven:

| Dimension | Fine-Grained Authority | Coarse-Grained Role |
| :--- | :--- | :--- |
| **Granularity** | Individual capability or action (`VIEWACCOUNT`, `VIEWBALANCE`, `APPROVELOAN`). | Aggregate persona grouping multiple capabilities (`ROLE_USER`, `ROLE_ADMIN`). |
| **Database Convention** | Stored verbatim (e.g., `VIEWACCOUNT`). | Stored with `ROLE_` prefix (e.g., `ROLE_USER`, `ROLE_ADMIN`). |
| **Java DSL Matcher** | `.hasAuthority("VIEWACCOUNT")`, `.hasAnyAuthority("VIEWACCOUNT", "VIEWCARDS")` | `.hasRole("USER")`, `.hasAnyRole("USER", "ADMIN")` |
| **Automatic Prefixing** | **None.** Exact string match against `GrantedAuthority.getAuthority()`. | **Automatic.** `hasRole("USER")` checks for `ROLE_USER` internally. |

!!! warning "The Double-Prefix Pitfall"
    Never pass `"ROLE_USER"` into `.hasRole("ROLE_USER")`. Spring Security's `AuthorityAuthorizationManager.hasRole()` automatically prepends `"ROLE_"`, resulting in a lookup for `"ROLE_ROLE_USER"`, which silently fails with `403 Forbidden`. Either store `"ROLE_USER"` in the database and pass `"USER"` to `hasRole()`, or pass `"ROLE_USER"` explicitly to `hasAuthority()`.

---

## 2. Relational Modeling: Normalized `authorities` Table

Storing a single `role` column on the `Customer` table breaks down as soon as a user holds multiple permissions. Section 9 introduces a normalized one-to-many `authorities` table:

```sql
CREATE TABLE `authorities` (
  `id` int NOT NULL AUTO_INCREMENT,
  `customer_id` int NOT NULL,
  `name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `customer_id` (`customer_id`),
  CONSTRAINT `authorities_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customer` (`customer_id`)
);

INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'VIEWACCOUNT');
INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'VIEWCARDS');
INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'VIEWLOANS');
INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'VIEWBALANCE');
```

When transitioning to Role-Based Access Control (RBAC), the records use the `ROLE_` prefix:

```sql
DELETE FROM `authorities`;
INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'ROLE_USER');
INSERT INTO `authorities` (`customer_id`, `name`) VALUES (1, 'ROLE_ADMIN');
```

### 2.1 JPA Entity Mapping (`Authority` & `Customer`)

```java
package com.eazybytes.model;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter @Setter
@Table(name = "authorities")
public class Authority {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    private String name;

    @ManyToOne
    @JoinColumn(name = "customer_id")
    private Customer customer;
}
```

In `Customer.java`, the collection must be fetched eagerly (`FetchType.EAGER`) or loaded inside an active transaction because `UserDetailsService` executes inside the security filter chain *outside* any controller transaction boundary:

```java
@OneToMany(mappedBy = "customer", fetch = FetchType.EAGER)
@JsonIgnore
private Set<Authority> authorities;
```

!!! caution "Why `FetchType.EAGER` Matters Here"
    `EazyBankUserDetailsService.loadUserByUsername()` runs inside `BasicAuthenticationFilter` before `DispatcherServlet` or any `@Transactional` service begins. If `authorities` were `FetchType.LAZY`, accessing `customer.getAuthorities()` after `customerRepository.findByEmail()` returns would throw `LazyInitializationException`.

### 2.2 Translating Database Authorities in `UserDetailsService`

```java
@Service
@RequiredArgsConstructor
public class EazyBankUserDetailsService implements UserDetailsService {

    private final CustomerRepository customerRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Customer customer = customerRepository.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException(
                        "User details not found for the user: " + username));

        List<GrantedAuthority> authorities = customer.getAuthorities().stream()
                .map(authority -> new SimpleGrantedAuthority(authority.getName()))
                .collect(Collectors.toList());

        return new User(customer.getEmail(), customer.getPwd(), authorities);
    }
}
```

---

## 3. Declarative Route Authorization in `SecurityFilterChain`

### 3.1 Authority-Based Configuration

```java
.authorizeHttpRequests((requests) -> requests
        .requestMatchers("/myAccount").hasAuthority("VIEWACCOUNT")
        .requestMatchers("/myBalance").hasAnyAuthority("VIEWACCOUNT", "VIEWBALANCE")
        .requestMatchers("/myLoans").hasAuthority("VIEWLOANS")
        .requestMatchers("/myCards").hasAuthority("VIEWCARDS")
        .requestMatchers("/user").authenticated()
        .requestMatchers("/notices", "/contact", "/error", "/register", "/invalidSession").permitAll())
```

### 3.2 Role-Based Access Control (RBAC) Configuration

```java
.authorizeHttpRequests((requests) -> requests
        .requestMatchers("/myAccount").hasRole("USER")
        .requestMatchers("/myBalance").hasAnyRole("USER", "ADMIN")
        .requestMatchers("/myLoans").hasRole("USER")
        .requestMatchers("/myCards").hasRole("USER")
        .requestMatchers("/user").authenticated()
        .requestMatchers("/notices", "/contact", "/error", "/register", "/invalidSession").permitAll())
```

### 3.3 Authorization Rule Evaluation Reference

| DSL Method | Semantics |
| :--- | :--- |
| `.permitAll()` | Unconditional access; no authentication or authorities required. |
| `.denyAll()` | Unconditional rejection (`401` if unauthenticated, `403` if authenticated). |
| `.authenticated()` | Requires a non-anonymous, authenticated `Authentication` principal. |
| `.hasAuthority("X")` | Requires exact match of `"X"` in `Authentication.getAuthorities()`. |
| `.hasAnyAuthority("X", "Y")` | Logical `OR`: caller possesses at least one listed authority. |
| `.hasRole("USER")` | Prepends `ROLE_` and checks for `"ROLE_USER"`. |
| `.hasAnyRole("USER", "ADMIN")` | Logical `OR`: caller possesses `ROLE_USER` or `ROLE_ADMIN`. |
| `.access(AuthorizationManager)` | Custom programmatic or SpEL-driven authorization evaluation. |

---

## 4. Authorization Failure Telemetry (`AuthorizationEvents` & `403`)

When a valid authenticated user lacks the required role or authority, `AuthorizationFilter` throws `AccessDeniedException`. `ExceptionTranslationFilter` catches it and invokes `CustomAccessDeniedHandler` (HTTP `403 Forbidden`), while Spring Security publishes an `AuthorizationDeniedEvent` for audit logging:

```java
package com.eazybytes.events;

import lombok.extern.slf4j.Slf4j;
import org.springframework.context.event.EventListener;
import org.springframework.security.authorization.event.AuthorizationDeniedEvent;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class AuthorizationEvents {

    @EventListener
    public void onFailure(AuthorizationDeniedEvent<?> deniedEvent) {
        log.error("Authorization failed for the user: {} due to: {}",
                deniedEvent.getAuthentication().get().getName(),
                deniedEvent.getAuthorizationResult().toString());
    }
}
```

!!! tip "HTTP 401 vs. HTTP 403 Semantics"
    - **401 Unauthorized:** Identity is missing, invalid, or expired (Authentication failure handled by `AuthenticationEntryPoint`).
    - **403 Forbidden:** Identity is verified, but the principal lacks the required role/authority (Authorization failure handled by `AccessDeniedHandler`).
