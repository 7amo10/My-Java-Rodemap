---
id: phase-4-week-12-section-15-oauth2-resource-server-keycloak
aliases: []
tags:
- oauth2
- resource-server
- keycloak
- jwt
- opaque-token
- introspection
- role-converter
- angular
- pkce
- mfa
- identity-brokering
- phase-4
---

# Section 15: Enterprise OAuth2 Resource Server & Keycloak Integration

## 1. Architectural Shift: Delegating Identity to an Enterprise Authorization Server

In Section 14, we integrated social logins (GitHub and Facebook) directly into Spring Boot. While convenient for personal blogs or consumer apps, social logins fail two critical enterprise requirements:

1. **Zero Control Over Roles & Authorities:** You cannot configure custom domain roles (`ROLE_USER`, `ROLE_ADMIN`, `ROLE_LOAN_OFFICER`) inside GitHub or Facebook's authorization servers.
2. **No Centralized Governance:** Enterprise banks require centralized Single Sign-On (SSO), password rotation policies, Multi-Factor Authentication (MFA), LDAP/Active Directory federation, and clustered high availability.

Instead of embedding login screens, `UserDetailsService`, `PasswordEncoder`, and JWT generation filters inside every microservice, enterprise architectures extract all identity concerns into a dedicated **Authorization Server** (**Keycloak**, **Okta**, or **Auth0**) and convert Spring Boot backends into stateless **OAuth 2.0 Resource Servers**.

```mermaid
flowchart LR
    SPA["Angular SPA (Port 4200)<br/>keycloak-angular (Auth Code + PKCE S256)"] -->|"1. Redirects for Login + TOTP MFA"| KC["Keycloak Authorization Server (Port 8180)<br/>Realm: eazybankdev"]
    KC -->|"2. Issues Signed RS256 JWT<br/>(realm_access.roles)"| SPA
    SPA -->|"3. Authorization: Bearer &lt;JWT&gt;"| RS["EazyBank Resource Server (Port 8080)<br/>oauth2ResourceServer()"]
    RS -->|"4a. JWT Mode: Fetch JWKS Public Keys (Cached)"| KC
    RS -.->|"4b. Opaque Mode: POST /introspect"| KC
    RS -->|"5. KeycloakRoleConverter"| CTX["SecurityContextHolder<br/>(ROLE_USER, ROLE_ADMIN)"]
```

### 1.1 Architectural Cleanup in the Resource Server

Transitioning `springsecsection_15` to an OAuth 2.0 Resource Server removes all local authentication responsibilities from the backend:

- **Removed Classes & Endpoints:** `JWTTokenGeneratorFilter`, `JWTTokenValidatorFilter`, `EazyBankUserDetailsService`, `EazyBankUsernamePwdAuthenticationProvider`, `EazyBankProdUsernamePwdAuthenticationProvider`, `PasswordEncoder`, `CompromisedPasswordChecker`, `/register`, and `/apiLogin`.
- **Retained Components:** `SecurityFilterChain`, `CorsConfigurationSource`, `CookieCsrfTokenRepository` + `CsrfCookieFilter`, `CustomAccessDeniedHandler`, and `AuthorizationFilter` role rules.

---

## 2. Keycloak Server Setup & `eazybankdev` Realm Topology

**Keycloak** (CNCF / Red Hat open-source IAM) implements OAuth 2.0, OAuth 2.1, OpenID Connect 1.0, and SAML 2.0 out of the box. In production, platform/DevOps teams deploy clustered Keycloak instances behind an ingress load balancer; locally, Keycloak runs via Docker or `kc.sh start-dev` on port `8180`:

```bash
docker run -p 8180:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.0.0 start-dev
```

### 2.1 Realm Isolation (`master` vs. `eazybankdev`)

Never create application users or clients inside Keycloak's built-in `master` realm (reserved strictly for super-admin realm management). Create a dedicated application realm named **`eazybankdev`**, exposing standard OIDC endpoints:

- **Discovery:** `http://localhost:8180/realms/eazybankdev/.well-known/openid-configuration`
- **Authorization:** `http://localhost:8180/realms/eazybankdev/protocol/openid-connect/auth`
- **Token:** `http://localhost:8180/realms/eazybankdev/protocol/openid-connect/token`
- **JWKS Public Keys:** `http://localhost:8180/realms/eazybankdev/protocol/openid-connect/certs`
- **Introspection:** `http://localhost:8180/realms/eazybankdev/protocol/openid-connect/token/introspect`

### 2.2 Roles, Users & Client Registrations

Inside the `eazybankdev` realm:

1. **Realm Roles:** Create `USER` and `ADMIN` (without `ROLE_` prefix—the Resource Server converter prepends `ROLE_`).
2. **Users:** Create `happy@example.com` (set permanent password, assign `USER` and `ADMIN` realm roles).
3. **Clients (4 Distinct Profiles):**

| Client ID | Client Authentication | Valid Flows / Settings | Purpose |
| :--- | :--- | :--- | :--- |
| **`eazybankapi`** | ON (`client_secret`) | Service Accounts Roles ON (`client_credentials`); assign `USER`/`ADMIN` to service account. | Machine-to-machine microservice calls (JWT). |
| **`eazybankintrospect`** | ON (`client_secret`) | Confidential client credentials for `/introspect` endpoint authentication. | Resource Server Opaque Token Introspection. |
| **`eazybankclient`** | ON (`client_secret`) | Standard Flow ON (`authorization_code`); Redirect URI: `https://oauth.pstmn.io/v1/callback`. | Confidential web backend / Postman Auth Code testing. |
| **`eazypublicclient`** | OFF (Public Client) | Standard Flow ON; PKCE `S256` enforced; Redirect URI: `http://localhost:4200/*`, `https://oauth.pstmn.io/v1/callback`; Web Origins: `http://localhost:4200`. | Angular SPA frontend (`bank-app-ui`). |

---

## 3. Converting Spring Boot into a JWT OAuth 2.0 Resource Server

### 3.1 Maven Dependency (`pom.xml`)

Replace JJWT dependencies with Spring Boot's official Resource Server starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

This pulls in `spring-security-oauth2-resource-server`, `spring-security-oauth2-jose`, and **Nimbus JOSE + JWT** (`NimbusJwtDecoder`) for RS256 signature verification.

### 3.2 How Spring Security Validates Bearer JWTs Internally

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Filter as BearerTokenAuthenticationFilter
    participant PM as ProviderManager
    participant JwtProv as JwtAuthenticationProvider
    participant Decoder as NimbusJwtDecoder (JWKS Cache)
    participant Conv as JwtAuthenticationConverter<br/>(KeycloakRoleConverter)
    participant Authz as AuthorizationFilter

    Client->>Filter: GET /myAccount (Authorization: Bearer <jwt>)
    Filter->>Filter: Extract Bearer token into BearerTokenAuthenticationToken
    Filter->>PM: authenticate(bearerToken)
    PM->>JwtProv: authenticate(bearerToken)
    JwtProv->>Decoder: decode(jwt)
    Note over Decoder: Verify RS256 signature using cached public keys<br/>from jwk-set-uri + validate exp & nbf
    Decoder-->>JwtProv: Verified Jwt object
    JwtProv->>Conv: convert(jwt)
    Conv-->>JwtProv: JwtAuthenticationToken(principal, authorities=[ROLE_USER, ROLE_ADMIN])
    JwtProv-->>Filter: Populates SecurityContextHolder
    Filter->>Authz: Evaluates .requestMatchers("/myAccount").hasRole("USER")
    Authz-->>Client: 200 OK

```

### 3.3 The Nested Claim Problem & `KeycloakRoleConverter`

By default, Spring Security's `JwtGrantedAuthoritiesConverter` only reads top-level `scope` or `scp` claims and prefixes them with `SCOPE_` (e.g., `SCOPE_openid`). Keycloak, however, places realm roles inside a nested JSON object `realm_access.roles`:

```json
{
  "sub": "8d4c91a2-7b22-4c11-9e10-123456789abc",
  "preferred_username": "happy@example.com",
  "email": "happy@example.com",
  "realm_access": {
    "roles": ["USER", "ADMIN"]
  },
  "scope": "openid profile email"
}
```

To map `realm_access.roles` into Spring Security's `ROLE_` convention, implement `Converter<Jwt, Collection<GrantedAuthority>>`:

```java
package com.eazybytes.config;

import org.springframework.core.convert.converter.Converter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.Jwt;

import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class KeycloakRoleConverter implements Converter<Jwt, Collection<GrantedAuthority>> {

    @Override
    @SuppressWarnings("unchecked")
    public Collection<GrantedAuthority> convert(Jwt source) {
        Map<String, Object> realmAccess = (Map<String, Object>) source.getClaims().get("realm_access");
        if (realmAccess == null || realmAccess.isEmpty()) {
            return new ArrayList<>();
        }
        return ((List<String>) realmAccess.get("roles")).stream()
                .map(roleName -> "ROLE_" + roleName)
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList());
    }
}
```

### 3.4 `ProjectSecurityConfig.java`, `UserController.java` & `application.properties`

Wire `KeycloakRoleConverter` into `JwtAuthenticationConverter` inside `ProjectSecurityConfig` (and `ProjectSecurityProdConfig`):

```java
@Bean
SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
    JwtAuthenticationConverter jwtAuthenticationConverter = new JwtAuthenticationConverter();
    jwtAuthenticationConverter.setJwtGrantedAuthoritiesConverter(new KeycloakRoleConverter());
    CsrfTokenRequestAttributeHandler csrfTokenRequestAttributeHandler = new CsrfTokenRequestAttributeHandler();

    http.sessionManagement(sessionConfig -> sessionConfig.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .cors(corsConfig -> corsConfig.configurationSource(request -> {
            CorsConfiguration config = new CorsConfiguration();
            config.setAllowedOrigins(Collections.singletonList("http://localhost:4200"));
            config.setAllowedMethods(Collections.singletonList("*"));
            config.setAllowCredentials(true);
            config.setAllowedHeaders(Collections.singletonList("*"));
            config.setExposedHeaders(Arrays.asList("Authorization"));
            config.setMaxAge(3600L);
            return config;
        }))
        .csrf(csrfConfig -> csrfConfig.csrfTokenRequestHandler(csrfTokenRequestAttributeHandler)
                .ignoringRequestMatchers("/contact", "/register")
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
        .addFilterAfter(new CsrfCookieFilter(), BasicAuthenticationFilter.class)
        .redirectToHttps((https) -> https.disable())
        .authorizeHttpRequests((requests) -> requests
                .requestMatchers("/myAccount").hasRole("USER")
                .requestMatchers("/myBalance").hasAnyRole("USER", "ADMIN")
                .requestMatchers("/myLoans").authenticated()
                .requestMatchers("/myCards").hasRole("USER")
                .requestMatchers("/user").authenticated()
                .requestMatchers("/notices", "/contact", "/error", "/register").permitAll());
    http.oauth2ResourceServer(rsc -> rsc.jwt(jwtConfigurer ->
            jwtConfigurer.jwtAuthenticationConverter(jwtAuthenticationConverter)));
    http.exceptionHandling(ehc -> ehc.accessDeniedHandler(new CustomAccessDeniedHandler()));
    return http.build();
}
```

In `application.properties`, point Spring Security to Keycloak's JWKS public-key endpoint:

```properties
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=${JWK_SET_URI:http://localhost:8180/realms/eazybankdev/protocol/openid-connect/certs}
```

And in `UserController.java`, `authentication.getName()` resolves the JWT's `sub` / `email` to load the customer's business profile:

```java
@RestController
@RequiredArgsConstructor
public class UserController {

    private final CustomerRepository customerRepository;

    @RequestMapping("/user")
    public Customer getUserDetailsAfterLogin(Authentication authentication) {
        Optional<Customer> optionalCustomer = customerRepository.findByEmail(authentication.getName());
        return optionalCustomer.orElse(null);
    }
}
```

---

## 4. Opaque Token Introspection Mode (`KeycloakOpaqueRoleConverter`)

If enterprise security policy prohibits exposing readable JWT claims to clients or mandates **instantaneous token revocation** (e.g., terminating a compromised session immediately without waiting for `exp`), switch the Resource Server to **Opaque Token Introspection (RFC 7662)**.

### 4.1 `KeycloakOpaqueRoleConverter.java`

When using introspection, Spring Security queries Keycloak's `/token/introspect` endpoint using HTTP Basic credentials (`eazybankintrospect`) and passes the parsed `OAuth2AuthenticatedPrincipal` to `OpaqueTokenAuthenticationConverter`:

```java
package com.eazybytes.config;

import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.core.OAuth2AuthenticatedPrincipal;
import org.springframework.security.oauth2.server.resource.introspection.OpaqueTokenAuthenticationConverter;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class KeycloakOpaqueRoleConverter implements OpaqueTokenAuthenticationConverter {

    @Override
    @SuppressWarnings("unchecked")
    public Authentication convert(String introspectedToken, OAuth2AuthenticatedPrincipal authenticatedPrincipal) {
        String username = authenticatedPrincipal.getAttribute("preferred_username");
        Map<String, Object> realmAccess = authenticatedPrincipal.getAttribute("realm_access");
        Collection<GrantedAuthority> roles = ((List<String>) realmAccess.get("roles")).stream()
                .map(roleName -> "ROLE_" + roleName)
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList());
        return new UsernamePasswordAuthenticationToken(authenticatedPrincipal.getName(), null, roles);
    }
}
```

### 4.2 Configuring `.opaqueToken()` in `ProjectSecurityConfig` & `application.properties`

```java
@Value("${spring.security.oauth2.resourceserver.opaque.introspection-uri}")
String introspectionUri;

@Value("${spring.security.oauth2.resourceserver.opaque.introspection-client-id}")
String clientId;

@Value("${spring.security.oauth2.resourceserver.opaque.introspection-client-secret}")
String clientSecret;

// Inside SecurityFilterChain:
http.oauth2ResourceServer(rsc -> rsc.opaqueToken(otc -> otc
        .authenticationConverter(new KeycloakOpaqueRoleConverter())
        .introspectionUri(this.introspectionUri)
        .introspectionClientCredentials(this.clientId, this.clientSecret)));
```

```properties
spring.security.oauth2.resourceserver.opaque.introspection-uri=${INTROSPECT_URI:http://localhost:8180/realms/eazybankdev/protocol/openid-connect/token/introspect}
spring.security.oauth2.resourceserver.opaque.introspection-client-id=${INTROSPECT_ID:eazybankintrospect}
spring.security.oauth2.resourceserver.opaque.introspection-client-secret=${INTROSPECT_SECRET}
```

---

## 5. Testing All OAuth 2.0 Grant Types via Postman

| Flow | Client ID | Key Request Parameters | Expected Outcome |
| :--- | :--- | :--- | :--- |
| **Client Credentials** | `eazybankapi` | `POST /token` with `grant_type=client_credentials`, `client_id`, `client_secret`, `scope=openid email profile` | Issues Access Token with Service Account's `USER`/`ADMIN` roles; calling `GET /myAccount` returns `200 OK`. |
| **Authorization Code** | `eazybankclient` | Auth URL + Token URL + Callback `https://oauth.pstmn.io/v1/callback` + `client_secret` | Browser redirects to Keycloak login; returns Access Token + Refresh Token. |
| **Authorization Code + PKCE** | `eazypublicclient` | Grant Type `Authorization Code (With PKCE)`, Challenge Method `SHA-256`, **no `client_secret`** | Postman computes `code_challenge` and exchanges `code` + `code_verifier` for tokens. |

---

## 6. Angular SPA Integration (`keycloak-angular` & `keycloak-js`)

In `Sources/SpringSecurity/Code/Week-12/section_15/bank-app-ui/`, custom Basic Auth / JWT `sessionStorage` logic is replaced by the official `keycloak-angular` and `keycloak-js` libraries:

### 6.1 Bootstrap Configuration (`app.module.ts`)

`APP_INITIALIZER` initializes Keycloak before Angular mounts routes, enforcing **PKCE (`S256`)** against the `eazybankdev` realm:

```typescript
function initializeKeycloak(keycloak: KeycloakService) {
  return () =>
    keycloak.init({
      config: {
        url: 'http://localhost:8180/',
        realm: 'eazybankdev',
        clientId: 'eazypublicclient',
      },
      initOptions: {
        pkceMethod: 'S256',
        redirectUri: 'http://localhost:4200/dashboard',
      },
      loadUserProfileAtStartUp: false
    });
}

@NgModule({
  imports: [BrowserModule, AppRoutingModule, FormsModule, KeycloakAngularModule, HttpClientModule, ...],
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: initializeKeycloak,
      multi: true,
      deps: [KeycloakService],
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

### 6.2 Login, Profile Hydration & SSO Logout (`header.component.ts`)

```typescript
public async ngOnInit() {
  this.isLoggedIn = await this.keycloak.isLoggedIn();
  if (this.isLoggedIn) {
    this.userProfile = await this.keycloak.loadUserProfile();
    this.user.authStatus = 'AUTH';
    this.user.name = this.userProfile.firstName || "";
    window.sessionStorage.setItem("userdetails", JSON.stringify(this.user));
  }
}

public login() {
  this.keycloak.login(); // Redirects to Keycloak login + MFA challenge
}

public logout() {
  let redirectURI: string = "http://localhost:4200/home";
  this.keycloak.logout(redirectURI); // Clears Keycloak SSO session & redirects home
}
```

`KeycloakAngularModule` automatically registers an HTTP interceptor that injects `Authorization: Bearer <access_token>` into every request to `localhost:8080` and silently uses Refresh Tokens (if enabled in Keycloak) to renew expired Access Tokens.

!!! tip "Refresh Tokens in High-Security Banking Applications"
    Whether to issue Refresh Tokens to browser SPAs depends on risk tolerance: for social or consumer portals, Refresh Tokens improve UX by keeping users signed in; for high-assurance banking portals, organizations often **disable Refresh Tokens** in favor of short-lived Access Tokens (`5–15 min`), forcing explicit re-authentication on expiry.

---

## 7. Zero-Code MFA & Social Identity Brokering in Keycloak

1. **Multi-Factor Authentication (TOTP / Authenticator App):**
   Inside Keycloak *Realm Settings $\rightarrow$ Authentication $\rightarrow$ Browser Flow*, setting **OTP Form** to *Required* automatically prompts users to scan a QR code on first login (Google Authenticator / FreeOTP) and enter a 6-digit TOTP code on every login—with **zero code changes** in Spring Boot or Angular.
2. **Social Identity Brokering (Solving Section 14's RBAC Gap):**
   Under Keycloak *Identity Providers*, you can register GitHub or Google **inside Keycloak** itself. Users authenticate via GitHub SSO, and Keycloak maps the federated identity to internal `eazybankdev` roles (`USER`, `ADMIN`) before issuing the Resource Server JWT—combining frictionless social login with full enterprise RBAC governance.
