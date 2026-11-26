---
id: phase-4-week-12-section-16-spring-authorization-server
aliases: []
tags:
- spring-authorization-server
- oauth2
- oauth2-1
- oidc
- jwks
- rsa
- registered-client
- token-customizer
- refresh-token
- opaque-token
- introspection
- phase-4
---

# Section 16: Building a Custom Spring Authorization Server

## 1. Buy vs. Build: Why Build a Custom Spring Authorization Server?

In Section 15, we delegated identity management to **Keycloak**, an off-the-shelf IAM product. While turnkey products like Keycloak, Okta, and Auth0 accelerate initial delivery, enterprise organizations frequently choose to build their own Authorization Server using **Spring Authorization Server** (`spring-boot-starter-oauth2-authorization-server`) when they require:

1. **Full Programmatic Control in Java/Spring:** Customizing token claims, multi-tenant client lookup, consent screens, and authentication providers directly inside Spring Boot without maintaining external non-JVM infrastructure.
2. **Direct Integration with Existing Identity Databases:** Authenticating Resource Owners seamlessly against existing relational schemas (`Customer` and `Authority` tables) using `UserDetailsService` and custom `AuthenticationProvider` beans.
3. **Specification Compliance:** Maintained by the Spring Security team to implement **OAuth 2.1** and **OpenID Connect 1.0** natively on top of Spring Security 6/7.

### 1.1 Keycloak / Okta vs. Spring Authorization Server

| Architectural Dimension | Turnkey IdP (Keycloak / Okta) | Custom Spring Authorization Server |
| :--- | :--- | :--- |
| **Time to Market** | Fast; admin console, UI themes, and MFA work out of the box. | Requires writing Spring Security config, client/user wiring, and optional custom UIs. |
| **Customization Depth** | Limited to SPI plugins / vendor extension points. | **Unlimited;** full Spring IoC, JPA, and custom filter access. |
| **Legacy DB Integration** | Requires user migration or custom User Storage SPI. | Native JPA/JDBC integration via `UserDetailsService`. |
| **Operational Footprint** | Separate vendor server/cluster to patch and operate. | Standard Spring Boot JAR/container managed in your existing CI/CD pipeline. |

```mermaid
flowchart TD
    subgraph AuthServer["Spring Authorization Server (Port 9000)"]
        direction TB
        F1["@Order(1) authorizationServerSecurityFilterChain<br/>/oauth2/authorize, /oauth2/token, /oauth2/jwks, /oauth2/introspect, /.well-known/openid-configuration"]
        F2["@Order(2) defaultSecurityFilterChain<br/>Form Login (/login) for Resource Owners"]
        REPO["RegisteredClientRepository<br/>(eazybankapi, eazybankintrospect, eazybankclient, eazypublicclient)"]
        JWK["JWKSource&lt;SecurityContext&gt;<br/>2048-bit RSA KeyPair Signing"]
        CUSTOM["OAuth2TokenCustomizer&lt;JwtEncodingContext&gt;<br/>Injects custom 'roles' claim"]
        AUTH_DB["EazyBankUserDetailsService +<br/>EazyBankUsernamePwdAuthenticationProvider (MySQL)"]
    end

    CLIENT["Client (Postman / Angular SPA / Service)"] -->|"1. Auth Code + PKCE / Client Credentials"| F1
    F2 -->|"2. Authenticates User"| AUTH_DB
    F1 -->|"3. Signs JWT with RSA Private Key"| JWK
    JWK --> CUSTOM
    CLIENT -->|"4. Authorization: Bearer &lt;token&gt;"| RS["EazyBank Resource Server (Port 8080)"]
    RS -->|"5a. JWT Mode: GET /oauth2/jwks<br/>5b. Opaque Mode: POST /oauth2/introspect"| F1
```

---

## 2. Project Bootstrap & Configuration (`authserver`)

The Authorization Server is created as an independent Spring Boot microservice (`server.port=9000`) alongside the Resource Server (`server.port=8080`):

### 2.1 Core Dependencies (`pom.xml`)

- `spring-boot-starter-oauth2-authorization-server`
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa` & `mysql-connector-j` (for authenticating users from MySQL `customer` and `authorities` tables)
- `lombok`

### 2.2 `application.properties`

```properties
spring.application.name=${AS_NAME:authserver}
server.port=${AS_SERVER_PORT:9000}
logging.level.org.springframework.security=${SPRING_SECURITY_LOG_LEVEL:TRACE}

spring.datasource.url=jdbc:mysql://${DATABASE_HOST:localhost}:${DATABASE_PORT:3306}/${DATABASE_NAME:eazybank}
spring.datasource.username=${DATABASE_USERNAME:root}
spring.datasource.password=${DATABASE_PASSWORD:root}
spring.jpa.show-sql=${JPA_SHOW_SQL:true}
spring.jpa.properties.hibernate.format_sql=${HIBERNATE_FORMAT_SQL:true}
```

---

## 3. Dual `SecurityFilterChain` Architecture (`@Order(1)` & `@Order(2)`)

Spring Authorization Server requires **two distinct, ordered `SecurityFilterChain` beans** inside `ProjectSecurityConfig`:

1. **`@Order(1)` `authorizationServerSecurityFilterChain`:**
   - Scoped strictly to OAuth 2.0 / OIDC protocol endpoints (`/oauth2/authorize`, `/oauth2/token`, `/oauth2/jwks`, `/oauth2/introspect`, `/userinfo`, `/.well-known/openid-configuration`) via `authorizationServerConfigurer.getEndpointsMatcher()`.
   - Enables OpenID Connect 1.0 (`.oidc(Customizer.withDefaults())`).
   - Redirects unauthenticated `TEXT_HTML` browser requests hitting `/oauth2/authorize` to `/login` using `LoginUrlAuthenticationEntryPoint("/login")`.
   - Configures `.oauth2ResourceServer(jwt)` so OIDC `/userinfo` and Dynamic Client Registration endpoints validate Bearer tokens.
2. **`@Order(2)` `defaultSecurityFilterChain`:**
   - Guards `/login` and any remaining routes with `.formLogin(Customizer.withDefaults())`, authenticating Resource Owners against MySQL.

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

    Client->>Filter: GET /myAccount (Authorization: Bearer [jwt])
    Filter->>Filter: Extract Bearer token into BearerTokenAuthenticationToken
    Filter->>PM: authenticate(bearerToken)
    PM->>JwtProv: authenticate(bearerToken)
    JwtProv->>Decoder: decode(jwt)
    Note over Decoder: Verify RS256 signature using cached public keys<br/>from jwk-set-uri + validate exp and nbf
    Decoder-->>JwtProv: Verified Jwt object
    JwtProv->>Conv: convert(jwt)
    Conv-->>JwtProv: JwtAuthenticationToken(principal, authorities=[ROLE_USER, ROLE_ADMIN])
    JwtProv-->>Filter: Populates SecurityContextHolder
    Filter->>Authz: Evaluates .requestMatchers("/myAccount").hasRole("USER")
    Authz-->>Client: 200 OK

```

### 3.1 `ProjectSecurityConfig.java` Filter Chains

```java
@Bean
@Order(1)
public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http,
        RegisteredClientRepository registeredClientRepository,
        AuthorizationServerSettings authorizationServerSettings) throws Exception {

    OAuth2AuthorizationServerConfigurer authorizationServerConfigurer =
            new OAuth2AuthorizationServerConfigurer();

    http.securityMatcher(authorizationServerConfigurer.getEndpointsMatcher())
        .with(authorizationServerConfigurer, (authorizationServer) ->
                authorizationServer.oidc(Customizer.withDefaults()))
        .authorizeHttpRequests((authorize) -> authorize.anyRequest().authenticated())
        .exceptionHandling((exceptions) -> exceptions
                .defaultAuthenticationEntryPointFor(
                        new LoginUrlAuthenticationEntryPoint("/login"),
                        new MediaTypeRequestMatcher(MediaType.TEXT_HTML)))
        .oauth2ResourceServer((resourceServer) -> resourceServer
                .jwt(Customizer.withDefaults()));

    return http.build();
}

@Bean
@Order(2)
public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests((authorize) -> authorize.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

---

## 4. Database-Backed Resource Owner Authentication

Inside `authserver`, user authentication is backed by the `eazybank` relational database (`Customer` and `Authority` entities):

### 4.1 `EazyBankUserDetailsService.java`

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

### 4.2 `EazyBankUsernamePwdAuthenticationProvider.java` & Password Beans

```java
@Component
@RequiredArgsConstructor
public class EazyBankUsernamePwdAuthenticationProvider implements AuthenticationProvider {

    private final UserDetailsService userDetailsService;
    private final PasswordEncoder passwordEncoder;

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String username = authentication.getName();
        String pwd = authentication.getCredentials().toString();
        UserDetails userDetails = userDetailsService.loadUserByUsername(username);
        if (passwordEncoder.matches(pwd, userDetails.getPassword())) {
            return new UsernamePasswordAuthenticationToken(username, pwd, userDetails.getAuthorities());
        } else {
            throw new BadCredentialsException("Invalid password!");
        }
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return (UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication));
    }
}
```

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

@Bean
public CompromisedPasswordChecker compromisedPasswordChecker() {
    return new HaveIBeenPwnedRestApiPasswordChecker();
}
```

---

## 5. Registering OAuth 2.0 Clients (`RegisteredClientRepository`)

`RegisteredClientRepository` stores registered OAuth 2.0 client metadata. For local demos we use `InMemoryRegisteredClientRepository`; in clustered production deployments, switch to **`JdbcRegisteredClientRepository`** alongside `JdbcOAuth2AuthorizationService` and `JdbcOAuth2AuthorizationConsentService` so issued codes and tokens survive restarts across nodes.

```java
@Bean
public RegisteredClientRepository registeredClientRepository() {
    // 1. Machine-to-Machine Client Credentials (Self-Contained JWT)
    RegisteredClient clientCredClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("eazybankapi")
            .clientSecret("{noop}VxubZgAXyyTq9lGjj3qGvWNsHtE4SqTq")
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .scopes(scopeConfig -> scopeConfig.addAll(List.of(OidcScopes.OPENID, "ADMIN", "USER")))
            .tokenSettings(TokenSettings.builder()
                    .accessTokenTimeToLive(Duration.ofMinutes(10))
                    .accessTokenFormat(OAuth2TokenFormat.SELF_CONTAINED)
                    .build())
            .build();

    // 2. Opaque Reference Token + Introspection Client
    RegisteredClient introspectClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("eazybankintrospect")
            .clientSecret("{noop}c1BK9Bg2REeydBbvUoUeKCbD2bvJzXGj")
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .scopes(scopeConfig -> scopeConfig.addAll(List.of(OidcScopes.OPENID)))
            .tokenSettings(TokenSettings.builder()
                    .accessTokenTimeToLive(Duration.ofMinutes(10))
                    .accessTokenFormat(OAuth2TokenFormat.REFERENCE)
                    .build())
            .build();

    // 3. Confidential Client (Authorization Code + Refresh Token Rotation)
    RegisteredClient authCodeClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("eazybankclient")
            .clientSecret("{noop}Qw3rTy6UjMnB9zXcV2pL0sKjHn5TxQqB")
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_POST)
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .redirectUri("https://oauth.pstmn.io/v1/callback")
            .scope(OidcScopes.OPENID).scope(OidcScopes.EMAIL)
            .tokenSettings(TokenSettings.builder()
                    .accessTokenTimeToLive(Duration.ofMinutes(10))
                    .refreshTokenTimeToLive(Duration.ofHours(8))
                    .reuseRefreshTokens(false) // Enforces Refresh Token Rotation
                    .accessTokenFormat(OAuth2TokenFormat.SELF_CONTAINED)
                    .build())
            .build();

    // 4. Public Client (SPA / Mobile) with Mandatory PKCE
    RegisteredClient pkceClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("eazypublicclient")
            .clientAuthenticationMethod(ClientAuthenticationMethod.NONE)
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .redirectUri("https://oauth.pstmn.io/v1/callback")
            .scope(OidcScopes.OPENID).scope(OidcScopes.EMAIL)
            .clientSettings(ClientSettings.builder().requireProofKey(true).build())
            .tokenSettings(TokenSettings.builder()
                    .accessTokenTimeToLive(Duration.ofMinutes(10))
                    .refreshTokenTimeToLive(Duration.ofHours(8))
                    .reuseRefreshTokens(false)
                    .accessTokenFormat(OAuth2TokenFormat.SELF_CONTAINED)
                    .build())
            .build();

    return new InMemoryRegisteredClientRepository(
            clientCredClient, introspectClient, authCodeClient, pkceClient);
}
```

### 5.1 Key Configuration Nuances & Debugging Pitfalls

| Setting | Purpose | Common Pitfall & Fix |
| :--- | :--- | :--- |
| **`ClientAuthenticationMethod`** | Defines how `/oauth2/token` authenticates the client (`CLIENT_SECRET_BASIC` header, `CLIENT_SECRET_POST` body, or `NONE` for public PKCE). | Postman sends `CLIENT_SECRET_BASIC` on **Refresh Token** requests even if the initial Auth Code flow used `CLIENT_SECRET_POST`. Registering **both** prevents `client_authentication_method_failed`. |
| **`reuseRefreshTokens(false)`** | Enables **Refresh Token Rotation**—each refresh call issues a new Refresh Token and invalidates the previous one. | Prevents replay of stolen refresh tokens. |
| **`requireProofKey(true)`** | Mandates PKCE (`code_challenge` + `code_verifier`) for public clients. | Rejects any `/oauth2/authorize` request missing `code_challenge`. |
| **`OAuth2TokenFormat`** | `SELF_CONTAINED` (JWT) vs. `REFERENCE` (Opaque UUID validated via `/oauth2/introspect`). | Never configure `jwk-set-uri` and `introspection-uri` active simultaneously in the Resource Server. |

---

## 6. Asymmetric RSA Signing (`JWKSource`) & Customizing JWT Claims (`OAuth2TokenCustomizer`)

### 6.1 RSA Key Pair, `JwtDecoder` & `AuthorizationServerSettings`

Spring Authorization Server signs JWTs using a 2048-bit RSA private key and exposes the public key set at `http://localhost:9000/oauth2/jwks`:

```java
@Bean
public JWKSource<SecurityContext> jwkSource() {
    KeyPair keyPair = generateRsaKey();
    RSAPublicKey publicKey = (RSAPublicKey) keyPair.getPublic();
    RSAPrivateKey privateKey = (RSAPrivateKey) keyPair.getPrivate();
    RSAKey rsaKey = new RSAKey.Builder(publicKey)
            .privateKey(privateKey)
            .keyID(UUID.randomUUID().toString())
            .build();
    return new ImmutableJWKSet<>(new JWKSet(rsaKey));
}

private static KeyPair generateRsaKey() {
    try {
        KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
        keyPairGenerator.initialize(2048);
        return keyPairGenerator.generateKeyPair();
    } catch (Exception ex) {
        throw new IllegalStateException(ex);
    }
}

@Bean
public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
    return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
}

@Bean
public AuthorizationServerSettings authorizationServerSettings() {
    return AuthorizationServerSettings.builder().build();
}
```

!!! caution "Ephemeral vs. Persistent RSA Keys in Production"
    Calling `KeyPairGenerator` at startup generates a brand-new RSA key pair on every restart, immediately invalidating all previously issued JWTs. Production deployments must load a persistent RSA key pair from a `.p12`/`.jks` KeyStore, AWS KMS, or HashiCorp Vault.

### 6.2 Injecting Custom `roles` Claims via `OAuth2TokenCustomizer`

Out of the box, Spring Authorization Server embeds only `scope` inside Access Tokens. By registering an `OAuth2TokenCustomizer<JwtEncodingContext>` bean, we inject a custom `roles` claim tailored to each grant type:

```java
@Bean
public OAuth2TokenCustomizer<JwtEncodingContext> jwtTokenCustomizer() {
    return (context) -> {
        if (context.getTokenType().equals(OAuth2TokenType.ACCESS_TOKEN)) {
            context.getClaims().claims((claims) -> {
                if (context.getAuthorizationGrantType().equals(AuthorizationGrantType.CLIENT_CREDENTIALS)) {
                    Set<String> roles = context.getClaims().build().getClaim("scope");
                    claims.put("roles", roles);
                } else if (context.getAuthorizationGrantType().equals(AuthorizationGrantType.AUTHORIZATION_CODE)) {
                    Set<String> roles = AuthorityUtils.authorityListToSet(context.getPrincipal().getAuthorities())
                            .stream()
                            .map(c -> c.replaceFirst("^ROLE_", ""))
                            .collect(Collectors.collectingAndThen(Collectors.toSet(), Collections::unmodifiableSet));
                    claims.put("roles", roles);
                }
            });
        }
    };
}
```

---

## 7. Connecting the Resource Server (`springsecsection_16`)

In `springsecsection_16` (port `8080`), we switch the Resource Server from Keycloak (port `8180`) to our custom Spring Authorization Server (port `9000`):

### 7.1 JWT Mode Configuration

```properties
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=${JWK_SET_URI:http://localhost:9000/oauth2/jwks}
```

Because `OAuth2TokenCustomizer` places roles directly under the top-level `"roles"` claim (rather than Keycloak's nested `realm_access.roles`), `KeycloakRoleConverter` reads `"roles"` directly:

```java
public class KeycloakRoleConverter implements Converter<Jwt, Collection<GrantedAuthority>> {
    @Override
    @SuppressWarnings("unchecked")
    public Collection<GrantedAuthority> convert(Jwt source) {
        ArrayList<String> roles = (ArrayList<String>) source.getClaims().get("roles");
        if (roles == null || roles.isEmpty()) {
            return new ArrayList<>();
        }
        return roles.stream()
                .map(roleName -> "ROLE_" + roleName)
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList());
    }
}
```

### 7.2 Opaque Reference Token Mode (`OAuth2TokenFormat.REFERENCE`)

When `introspectClient` requests an Opaque token, the Resource Server calls `/oauth2/introspect` on port `9000`:

```properties
spring.security.oauth2.resourceserver.opaque.introspection-uri=${INTROSPECT_URI:http://localhost:9000/oauth2/introspect}
spring.security.oauth2.resourceserver.opaque.introspection-client-id=${INTROSPECT_ID:eazybankintrospect}
spring.security.oauth2.resourceserver.opaque.introspection-client-secret=${INTROSPECT_SECRET:c1BK9Bg2REeydBbvUoUeKCbD2bvJzXGj}
```

```java
public class KeycloakOpaqueRoleConverter implements OpaqueTokenAuthenticationConverter {
    @Override
    @SuppressWarnings("unchecked")
    public Authentication convert(String introspectedToken, OAuth2AuthenticatedPrincipal authenticatedPrincipal) {
        ArrayList<String> roles = authenticatedPrincipal.getAttribute("scope");
        Collection<GrantedAuthority> grantedAuthorities = roles.stream()
                .map(roleName -> "ROLE_" + roleName)
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList());
        return new UsernamePasswordAuthenticationToken(
                authenticatedPrincipal.getName(), null, grantedAuthorities);
    }
}
```

---

## 8. End-to-End Postman Verification Matrix

| Endpoint / Flow | Client ID | Discovery / Token Endpoint | Verified Behavior |
| :--- | :--- | :--- | :--- |
| **OIDC Discovery** | — | `GET http://localhost:9000/.well-known/openid-configuration` | Publishes `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`. |
| **Client Credentials (JWT)** | `eazybankapi` | `POST http://localhost:9000/oauth2/token` (`scope=openid ADMIN USER`) | Returns RS256 JWT with `"roles": ["USER", "ADMIN"]`; `GET /myAccount` $\rightarrow$ `200 OK`. |
| **Authorization Code** | `eazybankclient` | Auth: `/oauth2/authorize`, Token: `/oauth2/token` (`scope=openid email`) | Redirects to `/login` on port 9000, authenticates against MySQL, issues JWT + Refresh Token. |
| **Authorization Code + PKCE** | `eazypublicclient` | Challenge `S256`, no `client_secret` | Enforces `requireProofKey(true)` and issues Access + Refresh Tokens. |
| **Refresh Token Rotation** | `eazybankclient` | `POST /oauth2/token` (`grant_type=refresh_token`) | Issues new Access Token + new Refresh Token (`reuseRefreshTokens=false`). |
| **Opaque Introspection** | `eazybankintrospect` | `POST /oauth2/introspect` | Resource Server validates Reference token remotely and maps `scope` to `ROLE_` authorities. |
