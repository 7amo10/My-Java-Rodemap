---
id: phase-4-index
aliases: [Phase 4, Spring, Spring Boot, Spring Ecosystem]
tags: [spring, spring-boot, phase-4, index, roadmap]
---

# Phase 4: Spring Ecosystem — Enterprise Microservices with Spring & Spring Boot

Master the Spring framework from first principles: IoC container internals, dependency injection mechanics, Spring Data JPA, REST API design, security, MVC web layers, advanced ORM relationships, and Aspect-Oriented Programming — building real production-grade systems at every step.

**Duration:** 10 Weeks  
**Primary Course:** Chad Darby's Spring Boot 3 & Spring 6 for Beginners  
**Companion Book:** Spring in Action (6th Edition) — Craig Walls (Manning, 2022)

---

## :material-bookshelf: Learning Resources

| Label | Resource | Coverage |
|-------|----------|----------|
| **Course** | Chad Darby — Spring Boot 4, Spring 7 & Hibernate for Beginners | Primary lecture content, all 10 sections |
| **Book A** | *Spring in Action (6th Ed.)* — Craig Walls | Ch 1–3, 5–8, 10, 15 |
| **Lab Repo** | [darbyluv2code/spring-boot-4-spring-7-hibernate-for-beginners](https://github.com/darbyluv2code/spring-boot-4-spring-7-hibernate-for-beginners) | Sections 01–11 |

> **Daily Time Budget:** 2.5–3.0 hours/day split as:
> - **45–60 min** — Core theory & lecture walkthrough
> - **30–45 min** — Spring in Action book reading
> - **60–75 min** — Practical engineering lab

---

## :material-folder-open: Weeks

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Week 1 — Spring Boot Core Foundations**

    ---

    Bootstrap projects with Spring Initializr, understand Maven build lifecycle, master auto-configuration, DevTools hot-reload, Actuator production endpoints, `@Value` property injection, and server configuration.

    **Books:** Spring in Action Ch 1 · Ch 18.1-18.2  
    **Lab Guide:** [Enterprise Service Metadata & Health Gateway](week-1-spring-boot-foundations/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-01](https://github.com/7amo10/Spring-Labs/tree/main/Week-01-Spring-Boot-Overview)

    [:octicons-arrow-right-24: Explore Week 1](week-1-spring-boot-foundations/index.md)

-   :material-injection-syringe:{ .lg .middle } **Week 2 — Spring Core: IoC, DI & Bean Lifecycle**

    ---

    Dissect the IoC container, compare constructor vs setter vs field injection, resolve multi-implementation ambiguity with `@Qualifier`/`@Primary`, manage bean scopes, implement lifecycle hooks, and wire 3rd-party classes via Java `@Configuration`.

    **Books:** Spring in Action Ch 1.1-1.2 · Ch 6.1-6.3  
    **Lab Guide:** [Dynamic Athletic Dispatcher & 3rd-Party Adapter](week-2-spring-core-ioc-di/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-02](https://github.com/7amo10/Spring-Labs/tree/main/Week-02-Spring-Core-IoC-Lifecycle)

    [:octicons-arrow-right-24: Explore Week 2](week-2-spring-core-ioc-di/index.md)

-   :material-database:{ .lg .middle } **Week 3 — Hibernate / JPA Data Access & DAO Layer**

    ---

    Bridge domain models to relational databases with Jakarta Persistence and Hibernate: entity lifecycle, `EntityManager` transactions, JPQL queries, dirty checking, DDL auto generation, and DAO layer patterns.

    **Books:** Spring in Action Ch 3  
    **Lab Guide:** [Student Information System DAO Tier](week-3-hibernate-jpa-crud/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-03](https://github.com/7amo10/Spring-Labs/tree/main/Week-03-Hibernate-JPA-CRUD)

    [:octicons-arrow-right-24: Explore Week 3](week-3-hibernate-jpa-crud/index.md)

-   :material-api:{ .lg .middle } **Week 4 — RESTful Services & Error Handling**

    ---

    Design and build production-grade REST APIs with Spring MVC: `@RestController`, HTTP verb semantics, Jackson data binding, global error handling via `@ControllerAdvice`, 3-tier layering with service transactions, and partial resource modifications via `PATCH`.

    **Books:** Spring in Action Ch 7 (pp. 163–174)  
    **Lab Guide:** [Corporate Enterprise Employee REST Gateway](week-4-restful-services/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-04](https://github.com/7amo10/Spring-Labs/tree/main/Week-04-RESTful-Services-Error-Handling)

    [:octicons-arrow-right-24: Explore Week 4](week-4-restful-services/index.md)

-   :material-magnify:{ .lg .middle } **Week 5 — Spring Data JPA, REST & OpenAPI**

    ---

    Eliminate DAO boilerplate with Spring Data JPA dynamic proxy repositories, leverage derived query methods, auto-generate hypermedia REST APIs with Spring Data REST, and integrate interactive Swagger UI documentation.

    **Books:** Spring in Action Ch 3.2.2–3.2.4 · Ch 7.2  
    **Lab Guide:** [Automated Paginated Fleet Management Service](week-5-spring-data-jpa-rest/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-05](https://github.com/7amo10/Spring-Labs/tree/main/Week-05-Spring-Data-JPA-and-REST)

    [:octicons-arrow-right-24: Explore Week 5](week-5-spring-data-jpa-rest/index.md)

-   :material-shield-lock:{ .lg .middle } **Week 6 — Stateless REST Security & RBAC**

    ---

    Secure REST APIs with Spring Security 6/7: stateless HTTP Basic authentication, BCrypt cryptographic password hashing, role-based access control (RBAC), and relational database authentication via `JdbcUserDetailsManager`.

    **Books:** Spring in Action Ch 5 · Ch 8  
    **Lab Guide:** [Tiered Access REST Security Shield](week-6-rest-security-rbac/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-06](https://github.com/7amo10/Spring-Labs/tree/main/Week-06-Stateless-REST-Security-Shield)

    [:octicons-arrow-right-24: Explore Week 6](week-6-rest-security-rbac/index.md)

-   :material-web:{ .lg .middle } **Week 7 — Spring MVC Web & Bean Validation**

    ---

    Build server-side rendered web applications using Spring MVC and Thymeleaf: `DispatcherServlet` front controller lifecycle, bidirectional form model data binding (`th:object`, `th:field`), input sanitization via `@InitBinder` and `StringTrimmerEditor`, declarative validation via Jakarta Bean Validation (`@NotNull`, `@Size`, `@Min`, `@Max`, `@Pattern`), and developing custom constraints (`@CorporateEmail`).

    **Books:** Spring in Action Ch 2 (Sections 2.1–2.3)  
    **Lab Guide:** [Corporate Registration Portal with Custom Constraint Validation](week-7-spring-mvc-validation/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-07](https://github.com/7amo10/Spring-Labs/tree/main/Week-07-Corporate-Registration-Portal)

    [:octicons-arrow-right-24: Explore Week 7](week-7-spring-mvc-validation/index.md)

-   :material-account-lock:{ .lg .middle } **Week 8 — Full-Stack MVC CRUD & Form-Based Security**

    ---

    Construct a production-grade full-stack web application: integrate Spring MVC controllers with Spring Data JPA repositories, eliminate duplicate submissions with the Post-Redirect-Get (PRG) pattern, configure custom Bootstrap 5 form login and logout flows, apply synchronized CSRF defenses, establish multi-tiered RBAC, and adapt dynamic UI elements via the Thymeleaf Spring Security 6 dialect.

    **Lab Guide:** [Secure Enterprise Employee Administration Portal](week-8-fullstack-mvc-security/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-08](https://github.com/7amo10/Spring-Labs/tree/main/Week-08-Secure-Employee-Administration-Portal)

    [:octicons-arrow-right-24: Explore Week 8](week-8-fullstack-mvc-security/index.md)

-   :material-graph:{ .lg .middle } **Week 9 — Advanced JPA Relational Mappings**

    ---

    Master complex entity relationships in Jakarta Persistence (JPA) and Hibernate: 1:1 bidirectional associations with `mappedBy`, 1:N bidirectional mapping, 1:N unidirectional collections, and M:N networks with `@JoinTable`. Eliminate N+1 select queries with JPQL `JOIN FETCH` and enforce programmatic foreign key dissociation protocols before deletion.

    **Lab Guide:** [University Academic & Course Enrollment Domain Model](week-9-advanced-jpa-mappings/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-09](https://github.com/7amo10/Spring-Labs/tree/main/Week-09-Academic-Enrollment-Domain-Model)

    [:octicons-arrow-right-24: Explore Week 9](week-9-advanced-jpa-mappings/index.md)

-   :material-eye:{ .lg .middle } **Week 10 — Aspect-Oriented Programming (AOP) & Spring Boot 4**

    ---

    Decouple cross-cutting technical concerns with Spring AOP runtime dynamic proxies. Master pointcut expressions, reusable catalogs, noise filtering, `@Order` precedence, and all five advice types (`@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around`). Navigate the self-invocation trap, explore Spring Integration, and implement Spring Boot 4 declarative URL path-segment API versioning.

    **Books:** Spring in Action Ch 10 (EIP) · Ch 15 (Actuator)  
    **Lab Guide:** [Automated Cross-Layer Security Audit & Execution Profiler](week-10-aop-spring-boot-4/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-10](https://github.com/7amo10/Spring-Labs/tree/main/Week-10-AOP-Security-Audit-Execution-Profiler)

    [:octicons-arrow-right-24: Explore Week 10](week-10-aop-spring-boot-4/index.md)

-   :material-shield-key:{ .lg .middle } **Week 11 — Enterprise Spring Security Architecture & Perimeters**

    ---

    Master the runtime architecture of Spring Security 6/7: deconstruct servlet filter dispatch (`DelegatingFilterProxy`, `FilterChainProxy`), architect custom `AuthenticationProvider` implementations, inject custom servlet filters, implement adaptive cryptographic password management with `DelegatingPasswordEncoder` and `CompromisedPasswordChecker`, and establish defenses against CORS and CSRF across Single-Page Application (SPA) architectures.

    **Lab Guide:** [Enterprise Banking Security Perimeter & Filter Pipeline](week-11-enterprise-spring-security/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-11](https://github.com/7amo10/Spring-Labs/tree/main/Week-11-Enterprise-Banking-Security-Perimeter)

    [:octicons-arrow-right-24: Explore Week 11](week-11-enterprise-spring-security/index.md)

-   :material-key-chain:{ .lg .middle } **Week 12 — Stateless JWT, Method Security & OAuth 2.0 / OIDC**

    ---

    Master advanced distributed Spring Security 6/7: granular RBAC (`hasAuthority` vs `hasRole`), custom filter interception (`addFilterBefore`, `addFilterAfter`, `addFilterAt`), stateless HMAC-SHA JWT authentication, SpEL method-level guards (`@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`), social login (`oauth2Login`), Keycloak Resource Servers, and custom Spring Authorization Server.

    **Lab Guide:** [Stateless JWT Security, Method Authorization & OAuth2 Resource Server](week-12-enterprise-spring-security/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-12](https://github.com/7amo10/Spring-Labs/tree/main/Week-12-Stateless-JWT-Method-Security-OAuth2-Resource-Server)

    [:octicons-arrow-right-24: Explore Week 12](week-12-enterprise-spring-security/index.md)

-   :material-test-tube:{ .lg .middle } **Week 13 — Spring Boot Testing: JUnit 5, TDD, Mockito & REST Verification**

    ---

    Master full-spectrum automated testing in Spring Boot 4: JUnit 5 assertions and lifecycle hooks, Red-Green-Refactor TDD with CSV-backed `@ParameterizedTest` matrices, Spring TestContext prototype checks, Mockito test doubles (`@Mock`, `@MockitoBean`, `@Spy`), `ReflectionTestUtils`, embedded H2 database integration (`@SqlGroup`, `JdbcTemplate`), Spring MVC `ModelAndViewAssert`, and REST API verification via `MockMvc` and `jsonPath`.

    **Lab Guide:** [Full-Spectrum Spring Boot Unit, TDD, Mockito & REST Testing](week-13-spring-boot-testing/lab-guide.md)  
    **Lab Repo:** [:material-github: 7amo10/Spring-Labs — Week-13](https://github.com/7amo10/Spring-Labs/tree/main/Week-13-Spring-Boot-Unit-Testing-TDD-Mockito-REST)

    [:octicons-arrow-right-24: Explore Week 13](week-13-spring-boot-testing/index.md)

</div>

---

## :material-timeline: Phase 4 Architecture

```mermaid
flowchart TD
    P3["Phase 3 - Jakarta EE 10<br/>helix-cortex capstone"]

    subgraph FOUNDATIONS["Weeks 1-2: Spring Foundations"]
        BOOT["Week 1 - Spring Boot<br/>Auto-config / Actuator<br/>Maven / DevTools"]
        CORE["Week 2 - Spring Core<br/>IoC / DI / Scopes<br/>Bean Lifecycle"]
    end

    subgraph DATA["Weeks 3-5: Data Layer"]
        JPA["Week 3 - Hibernate/JPA<br/>EntityManager / JPQL<br/>DAO Pattern"]
        REST["Week 4 - REST APIs<br/>@RestController<br/>ExceptionHandler"]
        SDATA["Week 5 - Spring Data<br/>JpaRepository / Paging<br/>OpenAPI"]
    end

    subgraph SECURITY["Week 6: Security"]
        SEC["Spring Security<br/>BCrypt / RBAC<br/>UserDetailsService"]
    end

    subgraph WEB["Weeks 7-8: MVC Web"]
        MVC["Week 7 - Spring MVC<br/>Thymeleaf / Validation"]
        CRUD["Week 8 - Full-Stack CRUD<br/>Auth Guards / Roles"]
    end

    subgraph ADVANCED["Weeks 9-10: Advanced"]
        ORM["Week 9 - Advanced ORM<br/>OneToMany / ManyToMany<br/>Cascade / Fetch"]
        AOP["Week 10 - AOP<br/>@Aspect / Pointcuts<br/>@Around advice"]
    end

    P3 --> FOUNDATIONS
    FOUNDATIONS --> DATA
    DATA --> SECURITY
    SECURITY --> WEB
    WEB --> ADVANCED
```

---

## :material-checkbox-marked-outline: Phase Progress

**Week 1 — Spring Boot Core Foundations**

- [ ] Spring Boot overview and philosophy
- [ ] Spring Initializr and Maven project structure
- [ ] Spring Boot Starters and parent BOM
- [ ] DevTools hot reload
- [ ] Actuator endpoints and security
- [ ] Command-line execution (fat JAR)
- [ ] @Value property injection
- [ ] Server configuration via application.properties
- [ ] Week 1 Lab: Enterprise Service Metadata & Health Gateway

**Week 2 — Spring Core: IoC, DI & Bean Lifecycle**

- [ ] Inversion of Control and the Spring Container
- [ ] Constructor injection (recommended)
- [ ] Setter injection and field injection
- [ ] Component scanning and @Component
- [ ] @Qualifier and @Primary for ambiguity resolution
- [ ] @Lazy initialization
- [ ] Singleton vs Prototype bean scopes
- [ ] @PostConstruct and @PreDestroy lifecycle hooks
- [ ] Java Config (@Configuration + @Bean)
- [ ] Week 2 Lab: Dynamic Athletic Dispatcher & 3rd-Party Adapter Service

**Week 3 — Hibernate / JPA Data Access & DAO Layer**

- [x] Entity mapping: `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`
- [x] Spring Boot auto-configuration for JPA and DataSource
- [x] DAO architecture and `EntityManager` constructor injection
- [x] CRUD operations: `persist()`, `find()`, `merge()`, `remove()`
- [x] JPQL queries: `TypedQuery`, filtering, sorting, named parameters
- [x] In-memory dirty checking vs explicit `merge()`
- [x] Bulk JPQL DML and First-Level Cache eviction considerations
- [x] Hibernate DDL auto schema generation (`spring.jpa.hibernate.ddl-auto`)
- [x] Week 3 Lab: Student Information System DAO Tier

**Week 4 — RESTful Services & Error Handling**

- [x] REST architecture constraints and HTTP verb semantics
- [x] Jackson JSON serialization (getters) and deserialization (setters/constructors)
- [x] `@RestController` and URI routing with `@PathVariable`
- [x] Controller-local vs Global exception handling (`@ControllerAdvice`)
- [x] Enterprise 3-tier layering (Controller -> Service -> DAO)
- [x] Service-tier transaction demarcation with `@Transactional`
- [x] Defensive `POST` primary key reset (`setId(0)`)
- [x] Partial entity modification via HTTP `PATCH` and Jackson `JsonMapper`
- [x] Week 4 Lab: Corporate Enterprise Employee REST Gateway

**Week 5 — Spring Data JPA, Automated Repositories & Spring Data REST**

- [x] Refactoring custom DAOs to `JpaRepository<Employee, Integer>`
- [x] Spring Data JPA dynamic runtime proxy generation
- [x] Derived query methods and method name parsing grammar
- [x] Custom JPQL queries with `@Query` and `@Param`
- [x] Hypermedia APIs via Spring Data REST (`spring-boot-starter-data-rest`)
- [x] HATEOAS HAL wire representation (`_embedded`, `_links`, `page`)
- [x] Overriding base paths and collection paths with `@RepositoryRestResource`
- [x] Client-controlled pagination (`?page=0&size=5`) and sorting (`?sort=lastName,desc`)
- [x] Automated interactive documentation via OpenAPI 3 & Swagger UI (`springdoc-openapi`)
- [x] Week 5 Lab: Automated Paginated Fleet Management Service

**Week 6 — Stateless REST Security & RBAC**

- [x] Spring Security architecture, `DelegatingFilterProxy`, and `FilterChainProxy`
- [x] Declaring custom `SecurityFilterChain` bean via modern Lambda DSL
- [x] Stateless HTTP Basic authentication and Base64 header decoding
- [x] Why CSRF is disabled for non-browser stateless REST APIs
- [x] In-memory user provisioning with `InMemoryUserDetailsManager`
- [x] Roles vs Authorities mental model and prefix rules (`ROLE_`)
- [x] Granular route authorization by HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- [x] Relational database authentication via `JdbcUserDetailsManager`
- [x] Standard Spring Security database schema (`users` and `authorities`)
- [x] Cryptographic password hashing using salted BCrypt (`BCryptPasswordEncoder`)
- [x] Adapting non-standard custom schemas via `setUsersByUsernameQuery()`
- [x] Week 6 Lab: Tiered Access REST Security Shield

**Week 7 — Spring MVC Web Architecture, Thymeleaf & Form Validation**

- [x] Front Controller pattern and `DispatcherServlet` internal processing lifecycle
- [x] `@Controller` vs `@RestController` and `Model` data dictionary contract
- [x] Request parameter extraction: `@RequestParam` vs low-level `HttpServletRequest`
- [x] Natural templating with Thymeleaf and expression evaluation syntax
- [x] Bidirectional form data binding via form-backing beans (`th:object`, `th:field`)
- [x] Dynamic dropdown selects, radio buttons, and checkboxes from external property files
- [x] Declarative integrity constraints via Jakarta Bean Validation (JSR-380)
- [x] Enforcing `@Valid` and strict `BindingResult` parameter adjacency rules
- [x] Input sanitization and whitespace bypass prevention with `@InitBinder` and `StringTrimmerEditor`
- [x] Localized type mismatch error handling via `messages.properties`
- [x] Authoring custom validation annotations (`@CorporateEmail`) and `ConstraintValidator`
- [x] Week 7 Lab: Corporate Registration Portal with Custom Constraint Validation

**Week 8 — Full-Stack Spring MVC CRUD & Form-Based Security**

- [x] Multi-tier full-stack architecture: Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Database
- [x] Spring Data JPA derived sorting queries (`findAllByOrderByLastNameAsc()`)
- [x] Add entity workflow with pre-populated form-backing model bean
- [x] Post-Redirect-Get (PRG) pattern eliminating duplicate form submissions on browser refresh
- [x] Update entity workflow with primary key preservation via hidden ID input field
- [x] Safe deletion workflows with confirmation modals and PRG redirects
- [x] Custom form-based login replacing HTTP Basic with Bootstrap 5 card layouts
- [x] Login failure handling via `?error` parameter and contextual alert rendering
- [x] Secure `POST /logout` handling with session invalidation, cookie clearing, and `?logout` confirmation
- [x] Synchronized CSRF token enforcement and automatic Thymeleaf `_csrf` form injection
- [x] Multi-tier Role-Based Access Control (RBAC) across `EMPLOYEE`, `MANAGER`, and `ADMIN`
- [x] Custom HTTP 403 access-denied view routing and active principal context display
- [x] Dynamic UI action button adaptation using Thymeleaf Spring Security 6 dialect (`sec:authorize`)
- [x] Production database authentication via `JdbcUserDetailsManager` with custom table queries
- [x] Week 8 Lab: Secure Enterprise Employee Administration Portal

**Week 9 — Advanced JPA & Hibernate: Relational Topologies & Fetch Optimization**

- [x] Symmetrical 1:1 bidirectional mapping with `mappedBy` and foreign key placement rules
- [x] Fine-tuning `CascadeType` policies (ALL vs PERSIST, MERGE, DETACH, REFRESH)
- [x] Child-only deletion and programmatic foreign key dissociation protocols
- [x] 1:N and N:1 bidirectional associations with symmetrical convenience synchronization methods
- [x] Safe deletion in 1:N graphs preserving un-cascaded entities via foreign key nullification
- [x] Fetch strategies: `FetchType.EAGER` vs `FetchType.LAZY` and JPA default fetch rules
- [x] Hibernate runtime bytecode proxies (`PersistentBag`) and `LazyInitializationException` anatomy
- [x] The N+1 select query problem: mathematical explosion and performance impact
- [x] Eliminating N+1 queries with single-statement JPQL `JOIN FETCH` graph retrieval
- [x] 1:N unidirectional mapping (`Course` $\rightarrow$ `Review`) with parent-level `@JoinColumn`
- [x] Full lifecycle delegation with `CascadeType.ALL` on composite child entities
- [x] M:N bidirectional mapping (`Course` $\leftrightarrow$ `Student`) via `@JoinTable`
- [x] The Peer Entity Preservation Rule: why `CascadeType.REMOVE` is prohibited in `@ManyToMany`
- [x] Safe deletion and dissociation in join tables when removing owning vs inverse entities
- [x] Week 9 Lab: University Academic & Course Enrollment Domain Model

**Week 10 — Aspect-Oriented Programming (AOP), Production Telemetry & Spring Boot 4 Updates**

- [x] Spring AOP dynamic proxy architecture: JDK Dynamic Proxies vs CGLIB bytecode subclasses
- [x] AspectJ pointcut expression grammar (`execution(...)`), return type, package, and parameter wildcards (`*`, `..`)
- [x] Centralized reusable pointcut catalogs with `@Pointcut` and Boolean composition (`&&`, `||`, `!`)
- [x] Noise filtering patterns: excluding getter and setter accessors from persistence pointcuts
- [x] Enforcing aspect precedence across multi-tier pipelines using `@Order(int)`
- [x] Runtime method introspection and argument inspection via `JoinPoint` and `MethodSignature`
- [x] In-place domain data post-processing and PII masking with `@AfterReturning`
- [x] Failure telemetry interception and exception propagation semantics with `@AfterThrowing`
- [x] Deterministic resource cleanup with `@After` (finally) advice
- [x] High-precision latency profiling and SLA violation alerting using `@Around` with `ProceedingJoinPoint`
- [x] Three-tier enterprise logging across Controller, Service, and DAO layers without business code intrusion
- [x] Diagnosing and solving the internal self-invocation proxy bypass trap
- [x] Spring Boot 4 / Spring Framework 7 declarative URL path-segment API versioning (`spring.mvc.apiversion.use.path-segment=1`)
- [x] Spring Integration enterprise patterns (channels, filters, transformers, routers, service activators)
- [x] Production observability and custom metrics with Spring Boot Actuator and Micrometer
- [x] Week 10 Lab: Automated Cross-Layer Security Audit & Execution Profiler

**Week 11 — Enterprise Spring Security: Filter Chains, Custom Providers, RBAC, CORS & CSRF**

- [x] Security architecture fundamentals: CIA Triad, AAA model, and default security auto-configuration
- [x] The Servlet Filter bridge: `DelegatingFilterProxy` delegation to `FilterChainProxy` (`springSecurityFilterChain`)
- [x] Modern component-based `SecurityFilterChain` bean declaration replacing `WebSecurityConfigurerAdapter`
- [x] Declarative route authorization rules via `authorizeHttpRequests()` and `requestMatchers()`
- [x] Fail-secure posture with explicit `anyRequest().denyAll()` vs `permitAll()`
- [x] Dual client entrypoints: Form Login session workflow vs stateless HTTP Basic Authentication
- [x] Identity retrieval contracts: `UserDetailsService` (read-only query) vs `UserDetailsManager` (CRUD lifecycle)
- [x] The `UserDetails` contract and evaluation of account state invariants (`isEnabled`, `isAccountNonLocked`)
- [x] In-memory identity provisioning with `InMemoryUserDetailsManager` and `User.withUsername()` builder
- [x] Overcoming JDBC schema limitations with Spring Data JPA and custom entity-backed `UserDetailsService`
- [x] Customer self-registration REST endpoint with cryptographic password hashing
- [x] Cryptographic taxonomy: encoding (Base64) vs encryption (AES) vs one-way hashing (BCrypt, Argon2)
- [x] Rainbow table mitigation using cryptographically secure unique salts per password
- [x] Hardware-accelerated brute-force mitigation using adaptive work factor tuning (cost factor $\ge 12$)
- [x] Zero-downtime cryptographic migration via `DelegatingPasswordEncoder` and algorithm prefix identifiers
- [x] Screening user credentials against public breach databases using Spring Security 6.3+ `CompromisedPasswordChecker`
- [x] Decoupling credential validation from identity loading by implementing custom `AuthenticationProvider`
- [x] `ProviderManager` multi-provider iteration and token matching via `supports(Class<?>)`
- [x] Environment-specific provider isolation using Spring `@Profile("prod")` vs `@Profile("!prod")`
- [x] Uniform JSON API error payloads using custom `AuthenticationEntryPoint` (401) and `AccessDeniedHandler` (403)
- [x] Session fixation defense via `sessionFixation(sf -> sf.changeSessionId())`
- [x] Concurrent login prevention and session limits using `.maximumSessions(1).maxSessionsPreventsLogin(true)`
- [x] Capturing live security success and failure audit events via asynchronous `@EventListener` methods
- [x] Browser Same-Origin Policy (SOP) fundamentals and preflight `OPTIONS` request handshakes
- [x] Restrictive CORS configuration with allowed origins, methods, credentials, and preflight max-age caching
- [x] Cross-Site Request Forgery (CSRF) threat analysis and the Synchronizer Token Pattern
- [x] Solving the Spring Security 6 deferred CSRF token trap for SPAs using custom `CsrfCookieFilter`
- [x] Week 11 Lab: Enterprise Banking Security Perimeter with Custom AuthenticationProvider & Filter Pipeline

**Week 12 — Stateless JWT, Method Security & OAuth 2.0 / OIDC**

- [x] Normalized `authorities` schema and `hasAuthority()` vs `hasRole()` (`ROLE_` prefix mechanics)
- [x] Custom servlet filter interception via `addFilterBefore`, `addFilterAfter`, and `addFilterAt`
- [x] Stateless JWT authentication (`SessionCreationPolicy.STATELESS`, `JWTTokenGeneratorFilter`, `JWTTokenValidatorFilter`, `/apiLogin`)
- [x] Declarative method-level security via `@EnableMethodSecurity` (`@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`)
- [x] OAuth 2.0 & OIDC architecture: Authorization Code, PKCE, Client Credentials, Refresh Token rotation, and ID vs Access Tokens
- [x] OAuth 2.0 Social Login integration via `oauth2Login()` and `ClientRegistrationRepository`
- [x] Enterprise OAuth2 Resource Server with Keycloak (`KeycloakRoleConverter`, `KeycloakOpaqueRoleConverter`)
- [x] Custom Spring Authorization Server with `RegisteredClientRepository`, RSA `JWKSource`, and `OAuth2TokenCustomizer`
- [x] Week 12 Lab: Stateless JWT Security, Method Authorization & OAuth2 Resource Server

**Week 13 — Spring Boot Testing: JUnit 5, TDD, Mockito & REST Verification**

- [x] JUnit 5 Jupiter assertions (`assertAll`, `assertSame`, `assertThrows`), lifecycle hooks, `@Order`, and conditional execution
- [x] Red-Green-Refactor TDD workflow and parameterized matrices (`@CsvSource`, `@CsvFileSource`)
- [x] Spring TestContext bootstrapping (`@SpringBootTest`), `@Value` injection, and prototype scope verification
- [x] Service isolation with Mockito (`@Mock`, `@InjectMocks`, `@Spy`, `@MockitoBean`, `doThrow`, `verify`)
- [x] Non-public member inspection and invocation via `ReflectionTestUtils`
- [x] Embedded H2 database integration testing with `JdbcTemplate`, primary key resets, and `@Sql` / `@SqlGroup`
- [x] Spring MVC Thymeleaf controller verification via `MockMvc` and `ModelAndViewAssert`
- [x] REST API JSON testing via `MockMvc`, `ObjectMapper`, `jsonPath`, and `@Transactional` rollbacks
- [x] Week 13 Lab: Full-Spectrum Spring Boot Unit, TDD, Mockito & REST Testing

---

*Phase 4 Start Date: 2026-10-01 | Target Completion: 2026-12-10*
