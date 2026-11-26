---
id: phase-4-week-12-section-10-custom-security-filters
aliases: []
tags:
- spring-security
- servlet-filter
- onceperrequestfilter
- filter-chain
- addfilterbefore
- addfilterafter
- addfilterat
- phase-4
---

# Section 10: Custom Security Filters & Filter Chain Interception

## 1. Servlet Filters & Spring Security Interception Architecture

Every HTTP request entering a Spring Boot application passes through the Servlet Container's filter chain before reaching `DispatcherServlet`. Spring Security hooks into this chain via `DelegatingFilterProxy` $\rightarrow$ `FilterChainProxy`, which orchestrates an ordered list of security filters inside `SecurityFilterChain`.

```mermaid
flowchart LR
    REQ["Incoming HTTP Request"] --> CORS["CorsFilter"]
    CORS --> CSRF["CsrfFilter"]
    CSRF --> BEFORE["RequestValidationBeforeFilter<br/>(addFilterBefore BasicAuth)"]
    BEFORE --> BASIC["BasicAuthenticationFilter"]
    BEFORE -.->|"Invalid Header -> 400"| ERR["Short-Circuit Response"]
    BASIC --> AT["AuthoritiesLoggingAtFilter<br/>(addFilterAt BasicAuth)"]
    BASIC --> AFTER["AuthoritiesLoggingAfterFilter<br/>(addFilterAfter BasicAuth)"]
    AFTER --> AUTHZ["AuthorizationFilter"]
    AUTHZ --> CTRL["Controller"]
```

### 1.1 Filter Base Contracts: `Filter` vs. `GenericFilterBean` vs. `OncePerRequestFilter`

| Base Class / Interface | Package | Characteristics & When to Use |
| :--- | :--- | :--- |
| `jakarta.servlet.Filter` | Jakarta Servlet API | Raw servlet contract (`init`, `doFilter`, `destroy`). Requires manual casting of `ServletRequest`/`ServletResponse` to HTTP types. |
| `GenericFilterBean` | `org.springframework.web.filter` | Spring-aware wrapper integrating `Environment` and init-params, but may execute multiple times on internal `RequestDispatcher.forward()` dispatches. |
| `OncePerRequestFilter` | `org.springframework.web.filter` | Guarantees `doFilterInternal()` runs **at most once per HTTP request**, even across internal forwards/includes. Preferred for JWT validation and security auditing. |

---

## 2. Filter Registration Methods in `HttpSecurity`

Spring Security enforces deterministic filter execution order using a global internal `FilterOrderRegistration` table. When registering a custom filter, you anchor it relative to a well-known framework filter:

1. **`addFilterBefore(customFilter, ExistingFilter.class)`:** Executes your custom filter **immediately before** the specified framework filter. Ideal for pre-validation, rate limiting, or JWT extraction before `BasicAuthenticationFilter`.
2. **`addFilterAfter(customFilter, ExistingFilter.class)`:** Executes your custom filter **immediately after** the specified framework filter. Ideal for post-authentication audit logging, CSRF cookie hydration, or JWT issuance.
3. **`addFilterAt(customFilter, ExistingFilter.class)`:** Registers your custom filter at the **exact same order position** as the target filter.

!!! caution "`addFilterAt()` Does NOT Replace the Target Filter"
    A common misconception is that `addFilterAt(myFilter, BasicAuthenticationFilter.class)` replaces `BasicAuthenticationFilter`. It does **not** replace it; both filters remain registered at the same order slot, and their relative execution order between each other is non-deterministic. Use `addFilterBefore` or `addFilterAfter` whenever strict ordering is required.

---

## 3. Implementing Custom Security Filters

### 3.1 Pre-Authentication Validation: `RequestValidationBeforeFilter`

This filter implements `jakarta.servlet.Filter` and inspects the `Authorization: Basic ...` header **before** `BasicAuthenticationFilter` decodes credentials and hits the database. If the Base64-decoded email contains `"test"`, it short-circuits immediately with `400 Bad Request`:

```java
package com.eazybytes.filter;

import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.util.StringUtils;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

import static org.springframework.http.HttpHeaders.AUTHORIZATION;

public class RequestValidationBeforeFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest req = (HttpServletRequest) request;
        HttpServletResponse res = (HttpServletResponse) response;
        String header = req.getHeader(AUTHORIZATION);

        if (null != header) {
            header = header.trim();
            if (StringUtils.startsWithIgnoreCase(header, "Basic ")) {
                byte[] base64Token = header.substring(6).getBytes(StandardCharsets.UTF_8);
                byte[] decoded;
                try {
                    decoded = Base64.getDecoder().decode(base64Token);
                    String token = new String(decoded, StandardCharsets.UTF_8);
                    int delim = token.indexOf(":");
                    if (delim == -1) {
                        throw new BadCredentialsException("Invalid basic authentication token");
                    }
                    String email = token.substring(0, delim);
                    if (email.toLowerCase().contains("test")) {
                        res.setStatus(HttpServletResponse.SC_BAD_REQUEST);
                        return; // Short-circuit: do NOT invoke chain.doFilter()
                    }
                } catch (IllegalArgumentException exception) {
                    throw new BadCredentialsException("Failed to decode basic authentication token");
                }
            }
        }
        chain.doFilter(request, response);
    }
}
```

### 3.2 Post-Authentication Audit: `AuthoritiesLoggingAfterFilter`

Positioned after `BasicAuthenticationFilter`, `SecurityContextHolder` is guaranteed to contain the authenticated `Authentication` object (if credentials were valid):

```java
package com.eazybytes.filter;

import jakarta.servlet.*;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;

import java.io.IOException;

@Slf4j
public class AuthoritiesLoggingAfterFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (null != authentication) {
            log.info("User {} is successfully authenticated and has the authorities {}",
                    authentication.getName(), authentication.getAuthorities().toString());
        }
        chain.doFilter(request, response);
    }
}
```

### 3.3 Same-Slot Execution: `AuthoritiesLoggingAtFilter`

```java
package com.eazybytes.filter;

import jakarta.servlet.*;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
public class AuthoritiesLoggingAtFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        log.info("Authentication Validation is in progress");
        chain.doFilter(request, response);
    }
}
```

---

## 4. Wiring Custom Filters in `ProjectSecurityConfig`

```java
.addFilterAfter(new CsrfCookieFilter(), BasicAuthenticationFilter.class)
.addFilterBefore(new RequestValidationBeforeFilter(), BasicAuthenticationFilter.class)
.addFilterAfter(new AuthoritiesLoggingAfterFilter(), BasicAuthenticationFilter.class)
.addFilterAt(new AuthoritiesLoggingAtFilter(), BasicAuthenticationFilter.class)
```

!!! warning "Always Call `chain.doFilter(request, response)` Unless Short-Circuiting"
    Forgetting `chain.doFilter(request, response)` silently terminates the request pipeline and returns an empty `200 OK` response without reaching downstream security filters or controllers. Only omit `chain.doFilter()` when explicitly rejecting a request with an error status (e.g., `SC_BAD_REQUEST`).

!!! note "Do Not Annotate Security Filters with `@Component` Unintentionally"
    If you annotate a `Filter` class with `@Component`, Spring Boot automatically registers it in the **global** Servlet Container filter chain *outside* `FilterChainProxy` as well, causing the filter to execute **twice** per request. Instantiate filters directly with `new` inside `SecurityFilterChain` unless you explicitly disable auto-registration via `FilterRegistrationBean`.
