---
id: phase-4-week-12-section-11-stateless-jwt-authentication
aliases: []
tags:
- spring-security
- jwt
- stateless
- jjwt
- hmac-sha
- session-management
- cors
- angular
- authentication-manager
- phase-4
---

# Section 11: Stateless Token-Based Authentication with JSON Web Tokens (JWT)

## 1. Stateful Sessions vs. Stateless Token Architecture

In traditional session-based Spring Security configurations, a successful login produces two browser cookies:

1. **`JSESSIONID`:** An opaque reference identifier pointing to an in-memory `HttpSession` on the backend server.
2. **`XSRF-TOKEN`:** A synchronizer cookie protecting browser state-changing requests against CSRF attacks.

While `JSESSIONID` avoids re-transmitting raw passwords on every request, server-side session storage creates severe architectural friction in modern distributed systems:

- **Horizontal Scaling Bottleneck:** When a microservice scales across multiple instances ($I_1, I_2, I_3$) behind a load balancer, a session created on $I_1$ is unknown to $I_2$ unless you introduce sticky sessions or a centralized Redis session cluster.
- **Cross-Platform & Mobile Friction:** Cookies are tightly coupled to browser Same-Origin policies and domain rules. Native iOS/Android apps and B2B API consumers work far more cleanly with explicit HTTP `Authorization` headers.
- **Database & Memory Pressure:** Retaining millions of active `HttpSession` objects consumes JVM heap and forces continuous session replication.

**JSON Web Tokens (JWT)** eliminate server-side session state entirely by embedding verified user identity, roles, and expiration timestamps inside a cryptographically signed token held by the client.

```mermaid
flowchart LR
    subgraph Stateful["Stateful Architecture (JSESSIONID)"]
        direction TB
        C1["Client (Cookie: JSESSIONID)"] --> LB1["Load Balancer (Sticky Session Required)"]
        LB1 --> S1["Instance 1 (Session Map)"]
        LB1 -.->|"Cache Miss if routed here!"| S2["Instance 2"]
    end

    subgraph Stateless["Stateless Architecture (JWT)"]
        direction TB
        C2["Client (Header: Authorization: Bearer/JWT)"] --> LB2["Load Balancer (Any Instance)"]
        LB2 --> M1["Instance 1 (Verify Signature Locally)"]
        LB2 --> M2["Instance 2 (Verify Signature Locally)"]
        LB2 --> M3["Instance 3 (Verify Signature Locally)"]
    end
```

### 1.1 Six Core Advantages of Token-Based Authentication

| Advantage | Architectural Mechanism |
| :--- | :--- |
| **1. Credential Minimization** | Raw username and password are sent **only once** during login; all subsequent API calls transmit only the scoped token. |
| **2. Built-in Expiration (`exp`)** | Tokens embed an immutable expiration timestamp (e.g., 8 hours). Even if intercepted, a leaked token becomes unusable automatically after its TTL. |
| **3. Cross-Domain & Mobile Ready** | Transmitted via standard HTTP `Authorization` headers rather than browser-bound cookies, working identically across SPAs, mobile apps, and IoT clients. |
| **4. Decoupled Auth & Resource Tiers** | Token issuance can be isolated into a dedicated Authentication Service while downstream microservices validate tokens independently. |
| **5. Zero Per-Request DB Lookups** | Because `username` and `authorities` travel inside verified claims, downstream endpoints populate `SecurityContextHolder` without querying `UserDetailsService`. |
| **6. True Horizontal Statelessness** | Any backend instance ($I_1, I_2, I_3$) holding the verification key can authenticate any request independently with zero shared session state. |

### 1.2 Opaque Tokens vs. Self-Contained JWTs

| Characteristic | Opaque Token (e.g. `JSESSIONID` / Reference UUID) | JSON Web Token (JWT) |
| :--- | :--- | :--- |
| **Structure** | Meaningless random string (`8f3c91a4-...`). | Structured Base64Url JSON (`Header.Payload.Signature`). |
| **Statefulness** | **Stateful:** Requires central DB, Redis, or `/introspect` lookup on validation. | **Stateless:** Self-contained; all claims reside inside the token. |
| **Validation Latency** | Network / DB I/O per validation. | Microsecond local CPU cryptographic verification. |
| **Revocation** | Instantaneous (delete token from store). | Cannot be revoked before `exp` without short TTLs or a distributed blocklist. |
| **Best Fit** | Internal networks requiring immediate kill-switch revocation. | Distributed microservices and high-throughput stateless APIs. |

---

## 2. Anatomy of a JSON Web Token (RFC 7519)

A compact JWS (JSON Web Signature) string consists of three Base64Url-encoded parts separated by dots (`.`):

```text
eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJFYXp5IEJhbmsiLCJ1c2VybmFtZSI6ImhhcHB5QGV4YW1wbGUuY29tIiwiYXV0aG9yaXRpZXMiOiJST0xFX1VTRVIiLCJleHAiOjE3MzI2NzgwMDB9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
\__________________/ \_____________________________________________________________________________________________________________________________/ \_________________________________________/
     1. Header                                                   2. Payload (Claims)                                                                          3. Signature
```

### 2.1 The Three Structural Components

1. **Header (Mandatory):** Metadata declaring the signing algorithm (`alg`) and token type (`typ`):
   ```json
   {
     "alg": "HS256",
     "typ": "JWT"
   }
   ```
2. **Payload / Claims (Mandatory):** JSON statements about the subject and token lifecycle:
   - **Registered Claims:** Standardized keys defined by RFC 7519 (`iss` issuer, `sub` subject, `aud` audience, `iat` issued-at, `exp` expiration, `jti` token ID).
   - **Private / Custom Claims:** Application-specific attributes such as `username` and `authorities`.
   ```json
   {
     "iss": "Eazy Bank",
     "sub": "JWT Token",
     "username": "happy@example.com",
     "authorities": "ROLE_USER,ROLE_ADMIN",
     "iat": 1732648000,
     "exp": 1732678000
   }
   ```
3. **Signature (Critical for Integrity):** Computed by hashing the encoded Header and Payload together with a server-side secret key:
   ```text
   HMACSHA256(
     base64UrlEncode(header) + "." + base64UrlEncode(payload),
     secretKey
   )
   ```

!!! warning "JWTs Are Signed, Not Encrypted (JWS vs. JWE)"
    Both the Header and Payload are **only Base64Url-encoded**—anyone who intercepts a JWT can paste it into `jwt.io` or run `base64 -d` to read every claim in plaintext. **Never** store raw passwords, SSNs, or sensitive secrets inside JWT claims. The cryptographic signature guarantees **tamper-proof integrity** (detecting any modification to the header or payload), not confidentiality.

---

## 3. Configuring Stateless Sessions, CORS & Filter Ordering

To replace `JSESSIONID` with stateless JWTs, install **JJWT 0.13.0** (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) in `pom.xml`:

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.13.0</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>
```

### 3.1 `ProjectSecurityConfig` Stateless Pipeline

In `ProjectSecurityConfig` (and `ProjectSecurityProdConfig`), four critical adjustments establish stateless JWT security:

1. **Remove `requireExplicitSave(false)` & `SessionCreationPolicy.ALWAYS`:** Switch to `SessionCreationPolicy.STATELESS` so Spring Security never creates an `HttpSession` or emits `JSESSIONID`.
2. **Expose `Authorization` Header in CORS:** Browsers block client-side JavaScript (`Angular` / `React`) from reading non-safelisted response headers unless the server explicitly lists them in `Access-Control-Expose-Headers` via `config.setExposedHeaders(Arrays.asList("Authorization"))`.
3. **Register JWT Filters Relative to `BasicAuthenticationFilter`:**
   - `JWTTokenValidatorFilter` **before** `BasicAuthenticationFilter` (validates incoming JWTs on protected API calls).
   - `JWTTokenGeneratorFilter` **after** `BasicAuthenticationFilter` (mints a signed JWT after `/user` login succeeds).
4. **Update Public & CSRF Rules for `/apiLogin`:** Permit `/apiLogin` and add it to `csrf.ignoringRequestMatchers()` if supporting JSON body login.

```java
http.sessionManagement(sessionConfig -> sessionConfig.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .cors(corsConfig -> corsConfig.configurationSource(new CorsConfigurationSource() {
        @Override
        public CorsConfiguration getCorsConfiguration(HttpServletRequest request) {
            CorsConfiguration config = new CorsConfiguration();
            config.setAllowedOrigins(Collections.singletonList("http://localhost:4200"));
            config.setAllowedMethods(Collections.singletonList("*"));
            config.setAllowCredentials(true);
            config.setAllowedHeaders(Collections.singletonList("*"));
            // Mandatory so SPA JavaScript can read the JWT from the response header
            config.setExposedHeaders(Arrays.asList("Authorization"));
            config.setMaxAge(3600L);
            return config;
        }
    }))
    .csrf(csrfConfig -> csrfConfig.csrfTokenRequestHandler(csrfTokenRequestAttributeHandler)
            .ignoringRequestMatchers("/contact", "/register", "/apiLogin")
            .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
    .addFilterAfter(new CsrfCookieFilter(), BasicAuthenticationFilter.class)
    .addFilterBefore(new RequestValidationBeforeFilter(), BasicAuthenticationFilter.class)
    .addFilterAfter(new AuthoritiesLoggingAfterFilter(), BasicAuthenticationFilter.class)
    .addFilterAt(new AuthoritiesLoggingAtFilter(), BasicAuthenticationFilter.class)
    .addFilterAfter(new JWTTokenGeneratorFilter(), BasicAuthenticationFilter.class)
    .addFilterBefore(new JWTTokenValidatorFilter(), BasicAuthenticationFilter.class)
    .redirectToHttps((https) -> https.disable())
    .authorizeHttpRequests((requests) -> requests
            .requestMatchers("/myAccount").hasRole("USER")
            .requestMatchers("/myBalance").hasAnyRole("USER", "ADMIN")
            .requestMatchers("/myLoans").hasRole("USER")
            .requestMatchers("/myCards").hasRole("USER")
            .requestMatchers("/user").authenticated()
            .requestMatchers("/notices", "/contact", "/error", "/register", "/invalidSession", "/apiLogin").permitAll());
```

---

## 4. End-to-End Runtime Flow & JWT Filter Implementations

```mermaid
sequenceDiagram
    autonumber
    actor Client as Angular SPA / API Client
    participant VAL as JWTTokenValidatorFilter<br/>(addFilterBefore BasicAuth)
    participant AUTH as BasicAuthenticationFilter /<br/>/apiLogin Endpoint
    participant GEN as JWTTokenGeneratorFilter<br/>(addFilterAfter BasicAuth)
    participant API as Protected REST Controller

    Note over Client, API: Phase 1: Initial Login (Basic Auth or POST /apiLogin)
    Client->>AUTH: GET /user (Authorization: Basic ...)
    AUTH->>AUTH: Validate Credentials via AuthenticationManager
    AUTH->>GEN: SecurityContext populated
    GEN->>GEN: Sign JWT with HMAC-SHA SecretKey
    GEN-->>Client: 200 OK + Header: Authorization: <jwt>

    Note over Client, API: Phase 2: Subsequent Stateless Requests
    Client->>VAL: GET /myAccount (Authorization: <jwt>)
    VAL->>VAL: Verify HMAC Signature & Expiration
    VAL->>VAL: Populate SecurityContextHolder (username, authorities)
    VAL->>API: Forward Request (BasicAuth skipped, already authenticated)
    API-->>Client: 200 OK + Account Data

```

### 4.1 Secret Constants (`ApplicationConstants.java`)

```java
package com.eazybytes.constants;

public final class ApplicationConstants {
    public static final String JWT_SECRET_KEY = "JWT_SECRET";
    public static final String JWT_SECRET_DEFAULT_VALUE = "jxgEQeXHuPq8VdbyYFNkANdudQ53YUn4";
    public static final String JWT_HEADER = "Authorization";
}
```

!!! important "Minimum Key Length for HMAC-SHA"
    `Keys.hmacShaKeyFor(...)` enforces RFC 7518 key length minimums: at least **256 bits (32 bytes)** for `HS256`. Providing a shorter secret throws `WeakKeyException` at runtime. In production, always inject `JWT_SECRET` from an environment variable or secret vault rather than relying on fallback defaults.

### 4.2 `JWTTokenGeneratorFilter.java`

Because `JWTTokenGeneratorFilter` extends `OncePerRequestFilter`, Spring's `getEnvironment()` helper is directly available inside the filter even though it is instantiated with `new` instead of `@Component`.

```java
package com.eazybytes.filter;

import com.eazybytes.constants.ApplicationConstants;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.core.env.Environment;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

import javax.crypto.SecretKey;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Date;
import java.util.stream.Collectors;

public class JWTTokenGeneratorFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (null != authentication) {
            Environment env = getEnvironment();
            if (null != env) {
                String secret = env.getProperty(ApplicationConstants.JWT_SECRET_KEY,
                        ApplicationConstants.JWT_SECRET_DEFAULT_VALUE);
                SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
                String jwt = Jwts.builder()
                        .issuer("Eazy Bank")
                        .subject("JWT Token")
                        .claim("username", authentication.getName())
                        .claim("authorities", authentication.getAuthorities().stream()
                                .map(GrantedAuthority::getAuthority)
                                .collect(Collectors.joining(",")))
                        .issuedAt(new Date())
                        .expiration(new Date((new Date()).getTime() + 30000000)) // ~8.3 hours
                        .signWith(secretKey)
                        .compact();
                response.setHeader(ApplicationConstants.JWT_HEADER, jwt);
            }
        }
        filterChain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
        // Generate JWT ONLY during login (/user)
        return !request.getServletPath().equals("/user");
    }
}
```

### 4.3 `JWTTokenValidatorFilter.java`

`JWTTokenValidatorFilter` runs before `BasicAuthenticationFilter`. If the `Authorization` header contains a JWT, it verifies the cryptographic signature and expiration (`parseSignedClaims(jwt)`), extracts `username` and `authorities`, and constructs an authenticated `UsernamePasswordAuthenticationToken`.

```java
package com.eazybytes.filter;

import com.eazybytes.constants.ApplicationConstants;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.core.env.Environment;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.authority.AuthorityUtils;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

import javax.crypto.SecretKey;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

public class JWTTokenValidatorFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        String jwt = request.getHeader(ApplicationConstants.JWT_HEADER);
        if (null != jwt) {
            try {
                Environment env = getEnvironment();
                if (null != env) {
                    String secret = env.getProperty(ApplicationConstants.JWT_SECRET_KEY,
                            ApplicationConstants.JWT_SECRET_DEFAULT_VALUE);
                    SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
                    if (null != secretKey) {
                        Claims claims = Jwts.parser()
                                .verifyWith(secretKey)
                                .build()
                                .parseSignedClaims(jwt)
                                .getPayload();
                        String username = String.valueOf(claims.get("username"));
                        String authorities = String.valueOf(claims.get("authorities"));
                        Authentication authentication = new UsernamePasswordAuthenticationToken(
                                username, null,
                                AuthorityUtils.commaSeparatedStringToAuthorityList(authorities));
                        SecurityContextHolder.getContext().setAuthentication(authentication);
                    }
                }
            } catch (Exception exception) {
                throw new BadCredentialsException("Invalid Token received!");
            }
        }
        filterChain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
        // Skip validation during /user login (which carries Basic credentials, not a JWT)
        return request.getServletPath().equals("/user");
    }
}
```

---

## 5. Failure Modes: Tampering & Expiration Verification

During runtime verification, JJWT rejects malformed, tampered, or expired tokens with specific exceptions caught inside `JWTTokenValidatorFilter`:

| Attack / Edge Scenario | JJWT Internal Exception | Security Outcome |
| :--- | :--- | :--- |
| **Payload Tampering** (e.g., editing 1 character of `authorities` or `username` in Base64) | `io.jsonwebtoken.security.SignatureException` (`"JWT signature does not match locally computed signature"`) | Caught $\rightarrow$ `BadCredentialsException("Invalid Token received!")` $\rightarrow$ HTTP `401 Unauthorized`. |
| **Expired Token** (e.g., setting TTL to `3000` ms and waiting 4 seconds) | `io.jsonwebtoken.ExpiredJwtException` (`"JWT expired ... milliseconds ago"`) | Caught $\rightarrow$ `BadCredentialsException("Invalid Token received!")` $\rightarrow$ HTTP `401 Unauthorized`. |
| **Malformed Token String** | `io.jsonwebtoken.MalformedJwtException` | Caught $\rightarrow$ `BadCredentialsException` $\rightarrow$ HTTP `401 Unauthorized`. |

---

## 6. Frontend SPA Integration 
Switching the backend from `JSESSIONID` cookies to `Authorization` JWT headers requires three coordinated updates in the Angular client :

1. **Store the JWT on Login (`login.component.ts`):**
   ```typescript
   validateUser(loginForm: NgForm) {
     this.loginService.validateLoginDetails(this.model).subscribe(
       responseData => {
         window.sessionStorage.setItem("Authorization",
           responseData.headers.get('Authorization')!);
         this.model = <any> responseData.body;
         this.model.authStatus = 'AUTH';
         window.sessionStorage.setItem("userdetails", JSON.stringify(this.model));
         let xsrf = getCookie("XSRF-TOKEN")!;
         window.sessionStorage.setItem("XSRF-TOKEN", xsrf);
         this.router.navigate(['dashboard']);
       });
   }
   ```
2. **Attach JWT in Outgoing Requests (`app.request.interceptor.ts`):**
   On initial login, `this.user.password` is present, so the interceptor sends `Basic <base64>`. On subsequent API calls, `this.user.password` is empty, so it falls back to `sessionStorage.getItem('Authorization')` and attaches the stored JWT alongside `X-XSRF-TOKEN`:
   ```typescript
   if (this.user && this.user.password && this.user.email) {
     httpHeaders = httpHeaders.append('Authorization', 'Basic ' + window.btoa(this.user.email + ':' + this.user.password));
   } else {
     let authorization = sessionStorage.getItem('Authorization');
     if (authorization) {
       httpHeaders = httpHeaders.append('Authorization', authorization);
     }
   }
   ```
3. **Clear Token on Logout (`logout.component.ts`):**
   ```typescript
   ngOnInit(): void {
     window.sessionStorage.setItem("userdetails", "");
     window.sessionStorage.setItem("Authorization", "");
     this.router.navigate(['/login']);
   }
   ```

---

## 7. Custom JSON Login Endpoint (`/apiLogin`) via `AuthenticationManager`

Many modern REST clients and mobile apps refuse HTTP Basic headers and instead submit credentials inside a JSON `POST /apiLogin` request body. Because `BasicAuthenticationFilter` and `UsernamePasswordAuthenticationFilter` do not parse custom JSON payloads, we authenticate programmatically inside `UserController` using an explicit `AuthenticationManager` bean.

### 7.1 DTO Records (`LoginRequestDTO` & `LoginResponseDTO`)

```java
public record LoginRequestDTO(String username, String password) {}

public record LoginResponseDTO(String status, String jwtToken) {}
```

### 7.2 Exposing `AuthenticationManager` Bean (`ProjectSecurityConfig` & `ProjectSecurityProdConfig`)

In non-production (`!prod`), wire `EazyBankUsernamePwdAuthenticationProvider`; in production (`prod`), wire `EazyBankProdUsernamePwdAuthenticationProvider`:

```java
@Bean
public AuthenticationManager authenticationManager(UserDetailsService userDetailsService,
        PasswordEncoder passwordEncoder) {
    EazyBankUsernamePwdAuthenticationProvider authenticationProvider =
            new EazyBankUsernamePwdAuthenticationProvider(userDetailsService, passwordEncoder);
    ProviderManager providerManager = new ProviderManager(authenticationProvider);
    providerManager.setEraseCredentialsAfterAuthentication(false);
    return providerManager;
}
```

### 7.3 Programmatic Authentication in `UserController.apiLogin()`

```java
@RestController
@RequiredArgsConstructor
public class UserController {

    private final CustomerRepository customerRepository;
    private final PasswordEncoder passwordEncoder;
    private final AuthenticationManager authenticationManager;
    private final Environment env;

    @PostMapping("/apiLogin")
    public ResponseEntity<LoginResponseDTO> apiLogin(@RequestBody LoginRequestDTO loginRequest) {
        String jwt = "";
        Authentication authentication = UsernamePasswordAuthenticationToken
                .unauthenticated(loginRequest.username(), loginRequest.password());
        Authentication authenticationResponse = authenticationManager.authenticate(authentication);

        if (null != authenticationResponse && authenticationResponse.isAuthenticated()) {
            if (null != env) {
                String secret = env.getProperty(ApplicationConstants.JWT_SECRET_KEY,
                        ApplicationConstants.JWT_SECRET_DEFAULT_VALUE);
                SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
                jwt = Jwts.builder()
                        .issuer("Eazy Bank")
                        .subject("JWT Token")
                        .claim("username", authenticationResponse.getName())
                        .claim("authorities", authenticationResponse.getAuthorities().stream()
                                .map(GrantedAuthority::getAuthority)
                                .collect(Collectors.joining(",")))
                        .issuedAt(new java.util.Date())
                        .expiration(new java.util.Date((new java.util.Date()).getTime() + 30000000))
                        .signWith(secretKey)
                        .compact();
            }
        }
        return ResponseEntity.status(HttpStatus.OK)
                .header(ApplicationConstants.JWT_HEADER, jwt)
                .body(new LoginResponseDTO(HttpStatus.OK.getReasonPhrase(), jwt));
    }
}
```

!!! caution "Common `/apiLogin` Implementation Pitfalls"
    1. **Missing `final` with `@RequiredArgsConstructor`:** Declaring `private Environment env;` without `final` causes Lombok to skip constructor injection, leaving `env == null` and returning an empty `jwtToken` despite a `200 OK` response.
    2. **Forgetting CSRF & `permitAll()`:** Because `POST /apiLogin` is a state-changing public endpoint, you must add `"/apiLogin"` to **both** `.requestMatchers(..., "/apiLogin").permitAll()` and `.csrf(c -> c.ignoringRequestMatchers("/contact", "/register", "/apiLogin"))`.
    3. **Missing `authorities` Claim in JWT:** Ensure your `AuthenticationProvider` populates `userDetails.getAuthorities()` on the returned `UsernamePasswordAuthenticationToken`. If `authorities` is empty in the generated JWT, all subsequent calls to `.hasRole("USER")` endpoints will fail with `403 Forbidden`.
