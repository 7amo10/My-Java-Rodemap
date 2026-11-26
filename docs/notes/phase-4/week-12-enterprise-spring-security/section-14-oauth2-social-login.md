---
id: phase-4-week-12-section-14-oauth2-social-login
aliases: []
tags:
- spring-security
- oauth2-client
- social-login
- github
- facebook
- common-oauth2-provider
- client-registration
- oauth2-authentication-token
- phase-4
---

# Section 14: OAuth 2.0 Social Login Integration 

## 1. Architectural Context: Social Login vs. Enterprise Identity Providers

When implementing OAuth 2.0 in Spring Boot, architects choose between two distinct deployment models:

1. **Model 1 — Third-Party Social Logins (This Section):** The Spring Boot application delegates user authentication to public Authorization Servers (GitHub, Google, Facebook) using `spring-boot-starter-oauth2-client`. Ideal for consumer blogs, developer portals, and lightweight web apps that want frictionless onboarding without storing passwords.
2. **Model 2 — Enterprise Identity Provider (Sections 15–16):** The organization operates its own Authorization Server (Keycloak, Okta, or Spring Authorization Server) to maintain full control over user provisioning, MFA policies, and fine-grained domain roles.

!!! warning "The Enterprise Authorization Limitation of Social Logins"
    Social providers like GitHub or Facebook **only solve Authentication (who the user is)**—they cannot manage application-specific **Authorization (roles like `ROLE_ADMIN`, `ROLE_LOAN_OFFICER`, `ROLE_USER`)**. You cannot log into GitHub or Meta's developer portal and assign custom banking authorities to your customers. Consequently, serious enterprise systems either map authenticated social identities to a local database authority table or deploy a dedicated enterprise Authorization Server.

---

## 2. Internal Filter Pipeline & Runtime Handshake

Enabling `.oauth2Login()` activates two core Spring Security filters inside `SecurityFilterChain`:

- **`OAuth2AuthorizationRequestRedirectFilter`:** Intercepts `/oauth2/authorization/{registrationId}`, generates a cryptographic `state` parameter (for CSRF protection), saves the authorization request, and issues a `302 Redirect` to the provider's `/authorize` endpoint.
- **`OAuth2LoginAuthenticationFilter`:** Listens on `/login/oauth2/code/{registrationId}` (default callback pattern), validates `state`, exchanges the authorization `code` + `client_secret` for an Access Token over a back-channel HTTP `POST`, fetches user profile attributes from `/userinfo`, and populates `SecurityContextHolder` with an `OAuth2AuthenticationToken`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Browser
    participant App as Spring Boot App<br/>(/secure)
    participant RedirFilter as OAuth2AuthorizationRequest<br/>RedirectFilter
    participant LoginFilter as OAuth2LoginAuthentication<br/>Filter
    participant GitHub as GitHub OAuth2 Server

    User->>App: GET /secure (Unauthenticated)
    App-->>User: Default Login Page (Form Login + GitHub / Facebook Links)
    User->>RedirFilter: Clicks "GitHub" -> GET /oauth2/authorization/github
    RedirFilter->>RedirFilter: Generate & store state parameter in session
    RedirFilter-->>User: 302 Redirect -> https://github.com/login/oauth/authorize?client_id=...&state=...
    User->>GitHub: Authenticate & Approve Consent
    GitHub-->>User: 302 Redirect -> /login/oauth2/code/github?code=abc123&state=...
    User->>LoginFilter: Deliver code & state
    LoginFilter->>LoginFilter: Verify state matches stored session request
    LoginFilter->>GitHub: Back-Channel POST /login/oauth/access_token (client_id + client_secret + code)
    GitHub-->>LoginFilter: Access Token
    LoginFilter->>GitHub: GET https://api.github.com/user (Bearer Access Token)
    GitHub-->>LoginFilter: User Profile JSON (login, id, email, avatar_url)
    LoginFilter->>LoginFilter: Populate SecurityContextHolder with OAuth2AuthenticationToken
    LoginFilter-->>User: 302 Redirect -> /secure -> 200 OK (secure.html)

```

---

## 3. Project Dependencies & Dual Login Configuration

### 3.1 Maven Dependencies (`pom.xml`)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

### 3.2 `ProjectSecurityConfig.java`

Chaining both `.formLogin(Customizer.withDefaults())` and `.oauth2Login(Customizer.withDefaults())` instructs Spring Security's `DefaultLoginPageGeneratingFilter` to render a unified login page offering **both** standard username/password authentication and OAuth 2.0 social login buttons:

```java
package com.eazybytes.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class ProjectSecurityConfig {

    @Bean
    SecurityFilterChain defaultSecurityFilterChain(HttpSecurity httpSecurity) throws Exception {
        httpSecurity.authorizeHttpRequests((requests) -> requests
                        .requestMatchers("/secure").authenticated()
                        .anyRequest().permitAll())
                .formLogin(Customizer.withDefaults())
                .oauth2Login(Customizer.withDefaults());
        return httpSecurity.build();
    }
}
```

### 3.3 Handling Dual `Authentication` Types in `SecureController.java`

At runtime, `SecurityContextHolder` holds a different `Authentication` implementation depending on how the user logged in:

- **Form Login:** `UsernamePasswordAuthenticationToken`
- **OAuth 2.0 Social Login:** `OAuth2AuthenticationToken` (wrapping `DefaultOAuth2User` or `DefaultOidcUser`)

```java
package com.eazybytes.controller;

import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.client.authentication.OAuth2AuthenticationToken;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class SecureController {

    @GetMapping("/secure")
    public String securePage(Authentication authentication) {
        if (authentication instanceof UsernamePasswordAuthenticationToken usernamePasswordToken) {
            System.out.println("Form Login Principal: " + usernamePasswordToken);
        } else if (authentication instanceof OAuth2AuthenticationToken oauth2Token) {
            System.out.println("OAuth2 Social Login Principal: " + oauth2Token);
        }
        return "secure.html";
    }
}
```

---

## 4. `ClientRegistrationRepository` & `CommonOAuth2Provider`

Spring Security models each external OAuth2 provider as a `ClientRegistration` instance containing `clientId`, `clientSecret`, `authorizationUri`, `tokenUri`, `userInfoUri`, `jwkSetUri`, `redirectUri`, and `scopes`. These registrations are stored in `ClientRegistrationRepository` (defaulting to `InMemoryClientRegistrationRepository`).

Because major providers share fixed protocol endpoints, Spring Security ships `CommonOAuth2Provider` (`GOOGLE`, `GITHUB`, `FACEBOOK`, `OKTA`) with all standard URIs pre-configured:

```mermaid
flowchart LR
    PROPS["application.properties<br/>spring.security.oauth2.client.registration.github.*"] --> ADAPTER["OAuth2ClientPropertiesRegistrationAdapter"]
    COMMON["CommonOAuth2Provider.GITHUB<br/>(Pre-built Auth/Token/UserInfo URIs)"] --> ADAPTER
    ADAPTER --> REG["ClientRegistration (github)"]
    REG --> REPO["InMemoryClientRegistrationRepository Bean"]
```

### 4.1 Approach A: Externalized Configuration (`application.properties`) — Recommended

When you use well-known registration IDs (`github`, `facebook`, `google`, `okta`), Spring Boot automatically matches them against `CommonOAuth2Provider` and registers `InMemoryClientRegistrationRepository`:

```properties
spring.application.name=springsecOAUTH2
spring.security.user.name=${SECURITY_USERNAME:eazybytes}
spring.security.user.password=${SECURITY_PASSWORD:12345}

spring.security.oauth2.client.registration.github.client-id=${GITHUB_CLIENT_ID}
spring.security.oauth2.client.registration.github.client-secret=${GITHUB_CLIENT_SECRET}

spring.security.oauth2.client.registration.facebook.client-id=${FACEBOOK_CLIENT_ID}
spring.security.oauth2.client.registration.facebook.client-secret=${FACEBOOK_CLIENT_SECRET}
```

### 4.2 Approach B: Programmatic Java Configuration

If you need to load client registrations dynamically from a database or customize scopes/redirect URIs in Java code, declare a `ClientRegistrationRepository` `@Bean` directly:

```java
@Bean
ClientRegistrationRepository clientRegistrationRepository() {
    ClientRegistration github = githubClientRegistration();
    ClientRegistration facebook = facebookClientRegistration();
    return new InMemoryClientRegistrationRepository(github, facebook);
}

private ClientRegistration githubClientRegistration() {
    return CommonOAuth2Provider.GITHUB.getBuilder("github")
            .clientId("your-github-client-id")
            .clientSecret("your-github-client-secret")
            .build();
}

private ClientRegistration facebookClientRegistration() {
    return CommonOAuth2Provider.FACEBOOK.getBuilder("facebook")
            .clientId("your-facebook-client-id")
            .clientSecret("your-facebook-client-secret")
            .build();
}
```

### 4.3 Approach Comparison

| Dimension | `application.properties` / YAML | Explicit `ClientRegistrationRepository` Bean |
| :--- | :--- | :--- |
| **Boilerplate** | Minimal; 2 properties per known provider. | Higher; explicit Java builder methods. |
| **Secret Management** | Seamlessly binds env vars (`${GITHUB_CLIENT_ID}`) or Vault configs. | Requires `@Value` or `Environment` injection to avoid hardcoding. |
| **Dynamic Multi-Tenancy** | Static at startup. | Can be backed by a custom JDBC/JPA `ClientRegistrationRepository`. |

---

## 5. External Provider Portal Registration & Operational Safeguards

When registering your application on external developer portals (**GitHub Developer Settings** $\rightarrow$ *OAuth Apps*, or **Meta for Developers** $\rightarrow$ *Facebook Login*):

1. **Exact Callback URL Contract:** Spring Security's `OAuth2LoginAuthenticationFilter` expects callbacks at `{baseUrl}/login/oauth2/code/{registrationId}`:
   - GitHub: `http://localhost:8080/login/oauth2/code/github`
   - Facebook: `http://localhost:8080/login/oauth2/code/facebook`
   Any mismatch in scheme, host, port, or path triggers `redirect_uri_mismatch` errors from the provider.
2. **Credential Hygiene:** Never commit live `client_id` / `client_secret` values to source control. Always inject secrets via environment variables or a secret manager, and decommission test OAuth apps on GitHub/Facebook once local experimentation concludes.
