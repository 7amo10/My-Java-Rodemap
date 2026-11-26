---
id: phase-4-week-12-lab-guide
aliases: []
tags:
- spring-security
- lab-guide
- jwt
- method-security
- oauth2
- resource-server
- keycloak
- phase-4
---

# Week 12 Lab Guide — Stateless JWT Security, Method Authorization & OAuth2 Resource Server

**GitHub Lab Repository:** [:material-github: 7amo10/Spring-Labs — Week-12-Stateless-JWT-Method-Security-OAuth2-Resource-Server](https://github.com/7amo10/Spring-Labs/tree/main/Week-12-Stateless-JWT-Method-Security-OAuth2-Resource-Server)

---

## 1. Lab Objective

Architect and implement a production-grade, stateless security perimeter for **ApexBank** using **Spring Boot 4** and **Spring Security 6.3+**. Transition from stateful HTTP sessions to stateless JSON Web Tokens (`SessionCreationPolicy.STATELESS`), construct an ordered filter pipeline (`RequestValidationFilter`, `JwtTokenValidatorFilter`, `JwtTokenGeneratorFilter`, `AuthoritiesLoggingAfterFilter`), enforce fine-grained business logic boundaries at the service tier using SpEL declarative method security (`@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`), and configure an OAuth2 Resource Server integrating enterprise identity federation via a custom `KeycloakRoleConverter`.

---

## 2. Architectural Blueprint

```mermaid
flowchart LR
    CLIENT["HTTP Client<br/>Basic Login / Bearer JWT / REST"] -->|"Request"| PIPELINE

    subgraph PIPELINE["Filter Chain Pipeline (Stateless)"]
        direction TB
        F1["1. RequestValidationFilter"]
        F2["2. JwtTokenValidatorFilter"]
        F3["3. BasicAuthenticationFilter"]
        F4["4. JwtTokenGeneratorFilter"]
        F5["5. AuthoritiesLoggingAfterFilter"]
        F1 --> F2 --> F3 --> F4 --> F5
    end

    PIPELINE -->|"Set Auth"| CTX["SecurityContextHolder<br/>Principal &amp; GrantedAuthorities"]
    CTX -->|"Invoke"| SVC

    subgraph SVC["Method Security Tier"]
        direction TB
        S1["@PreAuthorize('hasRole...')"]
        S2["@PostAuthorize('returnObject...')"]
        S3["@PreFilter &amp; @PostFilter"]
    end

    IDP["OAuth2 Resource Server<br/>KeycloakRoleConverter<br/>realm_access.roles Mapping"] -->|"Federated Roles"| SVC
    PIPELINE -.->|"Authorization: Bearer JWT"| CLIENT
```

---

## 3. Architectural Component Matrix

| Component Class | Spring Security Role | Architectural Responsibility |
| :--- | :--- | :--- |
| **`JwtSecurityConfig`** | Security Configuration | Configures dual filter chains, `STATELESS` session policy, CORS (`Authorization` exposed), password encoders, and custom filter ordering. |
| **`JwtTokenGeneratorFilter`** | Response Token Filter | Positioned after `BasicAuthenticationFilter`; generates HMAC-SHA signed JWTs upon login and writes them into response headers. |
| **`JwtTokenValidatorFilter`** | Request Token Filter | Positioned before `BasicAuthenticationFilter`; parses and verifies Bearer tokens, populating `SecurityContextHolder`. |
| **`RequestValidationFilter`** | Ingress Guard Filter | Validates Basic Auth credentials and query strings, terminating invalid requests with `400 Bad Request`. |
| **`AuthoritiesLoggingAfterFilter`** | Audit Logging Filter | Positioned after `BasicAuthenticationFilter`; logs principal names and verified granted authorities for system telemetry. |
| **`KeycloakRoleConverter`** | OAuth2 Claim Converter | Converts nested Keycloak `realm_access.roles` claims into `ROLE_` prefixed `GrantedAuthority` collections. |
| **`AccountService`** | Method-Secured Service | Enforces `@PreAuthorize` and `@PostAuthorize` guarantees on core retail account access. |
| **`TransactionService`** | Method-Secured Service | Enforces `@PreFilter` on incoming transfer batches and `@PostFilter` on historical transaction logs. |
| **`LoanService`** | Method-Secured Service | Enforces `@PreAuthorize` threshold checks on maximum allowable loan application amounts. |

---

## 4. Step-by-Step Implementation Flow

1. **Build Dependencies & Starters Configuration:**
   Configure `pom.xml` with `spring-boot-starter-security`, Spring Data JPA, Spring WebMVC, JJWT (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`), and `spring-boot-starter-security-oauth2-resource-server`.
2. **Domain Model & JPA Entities:**
   Implement relational entities for `BankUser`, `BankAuthority`, `BankAccount`, `BankTransaction`, `BankCard`, `BankLoan`, `PublicNotice`, and `SupportInquiry`.
3. **Stateless Session Security Configuration:**
   Configure `SessionCreationPolicy.STATELESS` and define custom CORS rules exposing the `Authorization` response header to frontend clients.
4. **Custom Security Filter Pipeline Construction:**
   Assemble and register the filter pipeline in exact sequence around `BasicAuthenticationFilter` to handle validation, parsing, and token generation.
5. **HMAC-SHA JWT Generation & Validation Logic:**
   Implement `JwtTokenGeneratorFilter` (issuing signed tokens) and `JwtTokenValidatorFilter` (verifying tokens and populating the `SecurityContextHolder`).
6. **Declarative Service Method-Level Security:**
   Annotate services with `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, and `@PostFilter` to safeguard transactions, loans, and customer accounts.
7. **OAuth2 Resource Server & Keycloak Role Converter:**
   Author `KeycloakRoleConverter` extracting roles from nested `realm_access` claims into standardized `ROLE_` authorities.
8. **Automated Test Suite Verification:**
   Execute 19 comprehensive unit and integration tests verifying token lifecycle, filter order, method guards, and OAuth2 resource server endpoints.

---

## 5. Verification & Empirical Validation Matrix

Execute the complete test suite from the repository root:

```bash
mvn -f Spring-Labs/Week-12-Stateless-JWT-Method-Security-OAuth2-Resource-Server/pom.xml clean test
```

| Test Case | Section | Verified Architectural Behavior |
| :--- | :--- | :--- |
| `testPublicNoticesEndpoint` | Sec 1 | Verifies public access to notices without credentials. |
| `testUnauthenticatedAccessRejected` | Sec 1, 4 | Asserts `401 Unauthorized` when accessing accounts without a token. |
| `testRequestValidationFilterBlocksQueryParam` | Sec 2 | Verifies filter rejects requests containing blocked parameter. |
| `testRequestValidationFilterBlocksProhibitedUser` | Sec 2 | Rejects Basic Auth requests with prohibited username pattern. |
| `testBasicLoginIssuesSignedJwt` | Sec 3 | Verifies login generates signed JWT in `Authorization` header. |
| `testAccessWithValidBearerJwt` | Sec 4 | Asserts `200 OK` accessing protected accounts via Bearer token. |
| `testExpiredJwtRejected` | Sec 4 | Asserts `401 Unauthorized` and rejection of expired JWT token. |
| `testTamperedJwtRejected` | Sec 4 | Asserts `401 Unauthorized` when signature does not match. |
| `testPreAuthorizePermitsValidLoan` | Sec 5 | Verifies `@PreAuthorize` permits loan within allowable limit. |
| `testPreAuthorizeRejectsExcessiveLoan` | Sec 5 | Asserts `403 Forbidden` when loan amount exceeds limit. |
| `testPostAuthorizeRejectsUnownedAccount` | Sec 6 | Asserts `403` when user attempts to access another user's account. |
| `testPreFilterTransactions` | Sec 7 | Verifies `@PreFilter` strips invalid items from transfer list. |
| `testPostFilterHistory` | Sec 7 | Verifies `@PostFilter` retains only owner transaction records. |
| `testPreFilterSupportInquiries` | Sec 7 | Confirms `@PreFilter` removes blocked sender inquiries. |
| `testFederatedEndpointWithMockJwt` | Sec 8 | Validates OAuth2 Resource Server access using Keycloak JWT. |
| `testFederatedAdminEndpointRejectsUser` | Sec 8 | Asserts `403` when non-admin accesses federated admin audit API. |
| `testConvertRealmRoles` | Sec 8 | Verifies converter prepends `ROLE_` to Keycloak realm roles. |
| `testConvertWithoutRoles` | Sec 8 | Asserts empty authority set when no roles exist in token. |
| `testConvertNullJwt` | Sec 8 | Asserts empty authority set when null JWT is supplied. |
