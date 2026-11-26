---
id: phase-4-week-12-index
tags: [spring, spring-security, jwt, method-security, oauth2, oidc, keycloak, authorization-server, phase-4]
---

# Week 12 — Advanced Spring Security: RBAC, Custom Filters, Stateless JWT, Method Security & OAuth 2.0 / OIDC

## Goal

Master advanced, distributed Spring Security 6/7 architectures for enterprise microservices and federated identity systems. Transition from coarse authentication to granular RBAC (`Authority` vs `ROLE_`), intercept servlet pipelines with custom security filters (`addFilterBefore`, `addFilterAfter`, `addFilterAt`), eliminate server-side session state using HMAC-SHA signed JSON Web Tokens (`SessionCreationPolicy.STATELESS`), enforce defense-in-depth at the service and repository layers via SpEL method security (`@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`), integrate social logins (`oauth2Login`), and architect OAuth 2.0 Resource Servers backed by both **Keycloak** and a custom **Spring Authorization Server**.

---

## :material-calendar: Week 12 Schedule

| Section / Topic | Focus Areas | Key Components / Annotations |
| :--- | :--- | :--- |
| **Section 9: Authorization — Authorities & Roles** | Fine-grained permissions vs RBAC, `ROLE_` prefix, normalized `authorities` table | `Authority`, `hasAuthority()`, `hasRole()`, `AuthorizationEvents` |
| **Section 10: Custom Security Filters** | Servlet filter interception, relative ordering, short-circuit validation | `Filter`, `OncePerRequestFilter`, `addFilterBefore()`, `addFilterAfter()`, `addFilterAt()` |
| **Section 11: Stateless JWT Authentication** | Opaque vs JWT anatomy, HMAC-SHA signing, stateless sessions, `/apiLogin` | `SessionCreationPolicy.STATELESS`, `JWTTokenGeneratorFilter`, `JWTTokenValidatorFilter`, `Jwts` |
| **Section 12: Method-Level Security & Filtering** | Service/repository AOP guards, SpEL evaluation, collection sanitization | `@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter` |
| **Section 13: OAuth 2.0 & OIDC Foundations** | Delegated authorization, 4 actors, Grant Types, PKCE, ID vs Access Tokens | Authorization Code, PKCE, Client Credentials, Refresh Token, OIDC |
| **Section 14: OAuth 2.0 Social Login** | `oauth2-client` starter, GitHub/Facebook integration, provider registration | `oauth2Login()`, `ClientRegistrationRepository`, `CommonOAuth2Provider`, `OAuth2AuthenticationToken` |
| **Section 15: OAuth2 Resource Server & Keycloak** | Externalized IdP federation, JWKS validation, Opaque Introspection, MFA | `oauth2ResourceServer()`, `KeycloakRoleConverter`, `KeycloakOpaqueRoleConverter` |
| **Section 16: Custom Spring Authorization Server** | Native OAuth 2.1 / OIDC server, RSA `JWKSource`, custom token claims | `RegisteredClientRepository`, `OAuth2TokenCustomizer`, `OAuth2TokenFormat` |
| **Enterprise Practical Lab** | Stateless JWT perimeter, SpEL method guards & federated Keycloak Resource Server | `JwtSecurityConfig`, `JwtTokenGeneratorFilter`, `JwtTokenValidatorFilter`, `KeycloakRoleConverter` |
| **Executive Architectural Summary** | Authorization matrix, JWT vs OAuth2 flows, method security cheatsheet | Full Week 12 reference matrix and production checklist |

---

## :material-sitemap: Architectural Progression

```mermaid
flowchart TD
    CLIENT["Client (Angular SPA / Mobile / Service)"]

    subgraph AUTH_SERVER["Identity & Token Issuance (Keycloak / Spring Auth Server)"]
        AS_AUTH["Auth Code + PKCE / Client Credentials"]
        AS_SIGN["RSA KeyPair / JWKSource (/oauth2/jwks)"]
    end

    subgraph FILTER_PIPELINE["Stateless Resource Server Filter Chain"]
        F_VAL["1. RequestValidationBeforeFilter / JwtTokenValidatorFilter"]
        F_AUTH["2. BasicAuthenticationFilter (Initial Login Only)"]
        F_GEN["3. JwtTokenGeneratorFilter / AuthoritiesLoggingAfterFilter"]
        F_RS["4. BearerTokenAuthenticationFilter (OAuth2 Resource Server)"]
        F_AUTHZ["5. AuthorizationFilter (hasRole / hasAuthority)"]
    end

    subgraph METHOD_TIER["Service & Repository Method Security (@EnableMethodSecurity)"]
        M_PRE["@PreAuthorize / @PreFilter"]
        M_POST["@PostAuthorize / @PostFilter"]
    end

    CLIENT -->|"OAuth2 / OIDC Login"| AS_AUTH
    AS_AUTH --> AS_SIGN
    AS_SIGN -->|"Signed JWT / Opaque Token"| CLIENT
    CLIENT -->|"Authorization: Bearer &lt;token&gt;"| F_VAL
    F_VAL --> F_AUTH
    F_AUTH --> F_GEN
    F_GEN --> F_RS
    F_RS --> F_AUTHZ
    F_AUTHZ --> M_PRE
    M_PRE --> M_POST
```

---

## :material-folder-open: Week 12 Content

<div class="grid cards" markdown>

-   :material-account-key:{ .lg .middle } **Section 9: Granular Authorization — Authorities & Roles**

    ---

    Normalized `authorities` schema, `FetchType.EAGER` requirements, `hasAuthority()` vs `hasRole()` `ROLE_` prefixing mechanics, and `AuthorizationDeniedEvent` telemetry.

    [:octicons-arrow-right-24: Read Section 9](section-9-authorization-roles-authorities.md)

-   :material-filter-cog:{ .lg .middle } **Section 10: Custom Security Filters & Pipeline Ordering**

    ---

    `Filter` vs `OncePerRequestFilter`, exact filter placement (`addFilterBefore`, `addFilterAfter`, `addFilterAt`), request pre-validation, and avoiding double-registration traps.

    [:octicons-arrow-right-24: Read Section 10](section-10-custom-security-filters.md)

-   :material-key-chain:{ .lg .middle } **Section 11: Stateless JWT Authentication**

    ---

    RFC 7519 JWT anatomy, `SessionCreationPolicy.STATELESS`, HMAC-SHA token generation and validation filters with JJWT, CORS `Authorization` header exposure, and `/apiLogin`.

    [:octicons-arrow-right-24: Read Section 11](section-11-stateless-jwt-authentication.md)

-   :material-shield-check:{ .lg .middle } **Section 12: Method-Level Security & Domain Filtering**

    ---

    `@EnableMethodSecurity`, SpEL invocation guards (`@PreAuthorize`, `@PostAuthorize`), in-flight collection filtering (`@PreFilter`, `@PostFilter`), and `@Secured` / `@RolesAllowed`.

    [:octicons-arrow-right-24: Read Section 12](section-12-method-level-security.md)

-   :material-protocol:{ .lg .middle } **Section 13: OAuth 2.0 & OIDC Foundations**

    ---

    Delegated authorization architecture, the 4 OAuth2 roles, Authorization Code, PKCE, Client Credentials, Refresh Token rotation, OIDC ID Tokens, and Opaque vs JWT validation.

    [:octicons-arrow-right-24: Read Section 13](section-13-oauth2-oidc-foundations.md)

-   :material-account-network:{ .lg .middle } **Section 14: OAuth 2.0 Social Login Integration**

    ---

    Enabling `oauth2Login()` with `spring-boot-starter-oauth2-client`, `ClientRegistrationRepository`, `CommonOAuth2Provider` for GitHub/Facebook, and `OAuth2AuthenticationToken`.

    [:octicons-arrow-right-24: Read Section 14](section-14-oauth2-social-login.md)

-   :material-server-security:{ .lg .middle } **Section 15: OAuth2 Resource Server & Keycloak**

    ---

    Integrating Keycloak realms, translating nested `realm_access.roles` claims via `KeycloakRoleConverter`, Opaque Token Introspection (`KeycloakOpaqueRoleConverter`), and Angular PKCE.

    [:octicons-arrow-right-24: Read Section 15](section-15-oauth2-resource-server-keycloak.md)

-   :material-certificate:{ .lg .middle } **Section 16: Custom Spring Authorization Server**

    ---

    Dual `SecurityFilterChain` architecture, `RegisteredClientRepository`, 2048-bit RSA `JWKSource`, `OAuth2TokenCustomizer`, database-backed login, and Reference Opaque tokens.

    [:octicons-arrow-right-24: Read Section 16](section-16-spring-authorization-server.md)

-   :material-flask:{ .lg .middle } **Lab Guide: Stateless JWT, Method Security & OAuth2 Resource Server**

    ---

    Build ApexBank's stateless security perimeter: custom filter chain, HMAC-SHA JWT filters, SpEL service guards, `KeycloakRoleConverter`, and 19 automated integration tests.

    [:octicons-arrow-right-24: Open Lab Guide](lab-guide.md)

-   :material-book-open-variant:{ .lg .middle } **Week 12 Architectural Summary**

    ---

    Unified reference covering authorization semantics, filter ordering, JWT vs OAuth2 Token topologies, Method Security cheatsheet, and production checklists.

    [:octicons-arrow-right-24: Read Summary](summary.md)

</div>
