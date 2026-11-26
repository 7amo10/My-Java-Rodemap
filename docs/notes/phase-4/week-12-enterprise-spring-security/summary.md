---
id: phase-4-week-12-summary
aliases: []
tags:
- spring-security
- rbac
- filter-chain
- jwt
- method-security
- oauth2
- oidc
- keycloak
- authorization-server
- summary
- phase-4
---

# Week 12 Executive Summary — Stateless JWT, Method Security & OAuth 2.0 / OIDC

## 1. Architectural Evolution Across Week 12

Week 12 completes the enterprise Spring Security progression—evolving from monolithic, session-backed RBAC perimeters into stateless, defense-in-depth microservices and federated OAuth 2.0 / OpenID Connect architectures:

```mermaid
flowchart LR
    S9["Sections 9–10<br/>Normalized RBAC &amp;<br/>Custom Servlet Filters"] --> S11["Section 11<br/>Stateless HMAC-SHA JWT<br/>(Zero JSESSIONID)"]
    S11 --> S12["Section 12<br/>AOP Method Security<br/>(@PreAuthorize / @PreFilter)"]
    S12 --> S13["Sections 13–14<br/>OAuth 2.0 / OIDC Specs &amp;<br/>Social Login Clients"]
    S13 --> S15["Section 15<br/>Keycloak Resource Server<br/>(JWKS &amp; Introspection)"]
    S15 --> S16["Section 16<br/>Custom Spring<br/>Authorization Server"]
```

---

## 2. Granular Authorization & Method-Level Security Matrix

### 2.1 URL-Level Authorization (`AuthorizationFilter`)

| DSL Method | Database Convention | Internal Check | Common Pitfall |
| :--- | :--- | :--- | :--- |
| `.hasAuthority("VIEWACCOUNT")` | `VIEWACCOUNT` | Exact string match (`GrantedAuthority.getAuthority()`). | Case-sensitive mismatch with DB `authorities.name`. |
| `.hasAnyAuthority("VIEWACCOUNT", "VIEWBALANCE")` | `VIEWACCOUNT`, `VIEWBALANCE` | Logical `OR` across exact strings. | — |
| `.hasRole("USER")` | `ROLE_USER` | Automatically prepends `ROLE_` $\rightarrow$ checks `ROLE_USER`. | Passing `"ROLE_USER"` into `.hasRole("ROLE_USER")` checks `ROLE_ROLE_USER` and fails with `403`. |
| `.hasAnyRole("USER", "ADMIN")` | `ROLE_USER`, `ROLE_ADMIN` | Logical `OR` after prepending `ROLE_`. | — |

### 2.2 Method-Level Security (`@EnableMethodSecurity`)

Activated via `@EnableMethodSecurity(jsr250Enabled = true, securedEnabled = true)` using Spring AOP dynamic proxies—protecting Controller, Service, Repository, and non-web beans (Kafka listeners, `@Scheduled` jobs, desktop clients):

| Annotation | Internal Interceptor | Timing | SpEL | Built-in Variables | Architectural Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`@PreAuthorize`** | `AuthorizationManagerBeforeMethodInterceptor` | Before method | **Yes** | `authentication`, `#arg` | Preferred guard; blocks execution before DB queries or writes run. |
| **`@PostAuthorize`** | `AuthorizationManagerAfterMethodInterceptor` | After method | **Yes** | `returnObject`, `authentication` | Inspects returned entity; never use on non-transactional writes. |
| **`@PreFilter`** | `PreFilterAuthorizationMethodInterceptor` | Before method | **Yes** | `filterObject` | Strips unauthorized input elements; requires mutable `Collection`. |
| **`@PostFilter`** | `PostFilterAuthorizationMethodInterceptor` | After method | **Yes** | `filterObject` | Strips unauthorized output elements; never return `List.of(...)`. |
| **`@Secured`** | `SecuredAuthorizationManager` | Before method | No | None | Legacy Spring role check; requires explicit `ROLE_` prefix. |
| **`@RolesAllowed`** | `Jsr250AuthorizationManager` | Before method | No | None | Portable Jakarta EE annotation; auto-prefixes `ROLE_`. |

---

## 3. Custom Security Filters & Stateless JWT Pipeline

### 3.1 Relative Filter Ordering Around `BasicAuthenticationFilter`

```mermaid
flowchart LR
    REQ["HTTP Request"] --> CORS["CorsFilter<br/>(exposedHeaders: Authorization)"]
    CORS --> CSRF["CsrfFilter"]
    CSRF --> VAL_REQ["RequestValidationBeforeFilter<br/>(addFilterBefore)"]
    VAL_REQ --> JWT_VAL["JWTTokenValidatorFilter<br/>(addFilterBefore)"]
    JWT_VAL --> BASIC["BasicAuthenticationFilter<br/>(+ AuthoritiesLoggingAtFilter via addFilterAt)"]
    BASIC --> JWT_GEN["JWTTokenGeneratorFilter<br/>(addFilterAfter -> /user only)"]
    JWT_GEN --> AUDIT["AuthoritiesLoggingAfterFilter<br/>(addFilterAfter)"]
    AUDIT --> AUTHZ["AuthorizationFilter"]
```

- **`addFilterBefore(f, Target.class)`:** Executes strictly *before* `Target` (ideal for `RequestValidationBeforeFilter` and `JWTTokenValidatorFilter`).
- **`addFilterAfter(f, Target.class)`:** Executes strictly *after* `Target` (ideal for `JWTTokenGeneratorFilter`, `AuthoritiesLoggingAfterFilter`, `CsrfCookieFilter`).
- **`addFilterAt(f, Target.class)`:** Shares the same order slot as `Target` (**does not replace** `Target`; relative order between them is non-deterministic).

### 3.2 Stateless JWT Architecture (`SessionCreationPolicy.STATELESS`)

- **JWS Structure:** `Base64Url(Header).Base64Url(Payload).Signature` (Header and Payload are **encoded, not encrypted**—never store secrets inside claims).
- **Signing & Parsing (`JJWT 0.13.0`):** `Keys.hmacShaKeyFor(...)` requires $\ge 256$-bit (32-byte) keys for `HS256`. Tampering throws `SignatureException`; expiry throws `ExpiredJwtException` $\rightarrow$ converted to `BadCredentialsException` (`401 Unauthorized`).
- **`shouldNotFilter()` Routing:** `JWTTokenGeneratorFilter` runs *only* on `/user` (`!path.equals("/user")`); `JWTTokenValidatorFilter` skips `/user` (`path.equals("/user")`).
- **Custom JSON Login (`/apiLogin`):** Exposes an explicit `AuthenticationManager` (`ProviderManager`) bean, permits `/apiLogin` in both `authorizeHttpRequests()` and `csrf.ignoringRequestMatchers()`, and signs the JWT inside `UserController`.

---

## 4. OAuth 2.0 & OpenID Connect (OIDC) Reference

### 4.1 Grant Type Decision Tree

```mermaid
flowchart TD
    START["Select OAuth 2.0 Grant Type"] --> Q1{"Human User<br/>Involved?"}
    Q1 -->|"No (Microservice / Batch)"| CC["Client Credentials Grant<br/>(grant_type=client_credentials)"]
    Q1 -->|"Yes"| Q2{"Browser / Keyboard<br/>Available?"}
    Q2 -->|"No (Smart TV / IoT)"| DC["Device Authorization Grant"]
    Q2 -->|"Yes"| Q3{"Confidential Backend<br/>with client_secret?"}
    Q3 -->|"Yes"| AC["Authorization Code Grant<br/>(+ Refresh Token Rotation)"]
    Q3 -->|"No (SPA / Mobile)"| PKCE["Authorization Code + PKCE (S256)<br/>(NEVER Implicit Grant)"]
```

### 4.2 Token & Validation Strategy Matrix

| Token / Strategy | Format | Audience | Revocation & Performance |
| :--- | :--- | :--- | :--- |
| **Access Token (JWT)** | Self-contained JWS (`RS256`) | Resource Server | Microsecond local verification via cached `jwks_uri`; use short TTLs (`5–15 min`). |
| **Access Token (Opaque)** | Reference string | Resource Server | Remote `POST /introspect`; adds network hop, supports **instantaneous revocation**. |
| **ID Token (OIDC)** | Always a signed JWT | **Client App only** | Proves user authentication (`sub`, `email`, `nonce`); never sent to Resource Servers. |
| **Refresh Token** | Opaque string | Authorization Server | Renews Access Tokens silently; enforce rotation via `reuseRefreshTokens(false)`. |

---

## 5. Federated Architectures: Social Login vs. Keycloak vs. Spring Auth Server

| Architecture | Dependencies | Role / Authority Mapping | Best Fit |
| :--- | :--- | :--- | :--- |
| **Social Login Client (Sec 14)** | `oauth2-client` | No custom RBAC in provider (`OAuth2AuthenticationToken`). | Consumer apps, blogs, rapid onboarding. |
| **Keycloak Resource Server (Sec 15)** | `oauth2-resource-server` | `KeycloakRoleConverter` (`realm_access.roles`) or `KeycloakOpaqueRoleConverter`. | Enterprise SSO, zero-code TOTP MFA, LDAP/social brokering. |
| **Spring Authorization Server (Sec 16)** | `oauth2-authorization-server` | `OAuth2TokenCustomizer` injects `"roles"` claim; dual `@Order(1)`/`@Order(2)` chains; MySQL `UserDetailsService`. | Full Java/Spring programmatic control over OAuth 2.1 / OIDC server. |

---

## 6. Production Hardening & Debugging Checklist

1. **Avoid Double Filter Execution:** Never annotate custom security `Filter` classes with `@Component` unless you disable servlet auto-registration via `FilterRegistrationBean.setEnabled(false)`; instantiate them with `new` inside `SecurityFilterChain`.
2. **Prevent `LazyInitializationException` in `UserDetailsService`:** Keep `Customer.authorities` as `FetchType.EAGER` (or fetch via `JOIN FETCH` query) because `UserDetailsService` executes inside the filter chain outside controller `@Transactional` boundaries.
3. **CORS `Authorization` Header Exposure:** Always configure `config.setExposedHeaders(Arrays.asList("Authorization"))` when browser SPAs read JWTs from HTTP response headers.
4. **Lombok `@RequiredArgsConstructor` Injection:** Mark injected fields (`Environment`, `AuthenticationManager`) as `final`; forgetting `final` leaves the field `null` at runtime.
5. **Refresh Token Client Auth Methods:** Register both `CLIENT_SECRET_POST` and `CLIENT_SECRET_BASIC` on confidential Authorization Code clients in `RegisteredClientRepository` to support diverse OAuth2 client libraries.
6. **Persistent Asymmetric Keys:** Replace startup `KeyPairGenerator` calls in Spring Authorization Server with persistent RSA keys loaded from a KeyStore, KMS, or HashiCorp Vault before deploying to production clusters.
