---
id: phase-4-week-13-index
tags: [spring, spring-boot, testing, junit5, tdd, mockito, mockmvc, rest-testing, phase-4]
---

# Week 13 — Spring Boot Testing: JUnit 5, TDD, Mockito, Database & REST API Verification

## Goal

Master full-spectrum automated testing in **Spring Boot 4** and **JUnit 5**: from foundational Jupiter assertions, lifecycle hooks, and conditional execution guards to strict Red-Green-Refactor Test-Driven Development (TDD) with CSV-backed `@ParameterizedTest` matrices, Spring TestContext bean/prototype verification, Mockito test double isolation (`@Mock`, `@InjectMocks`, `@MockitoBean`), `ReflectionTestUtils`, embedded H2 database integration testing (`JdbcTemplate`, `@SqlGroup`, `@Transactional`), Spring MVC `ModelAndViewAssert` validation, and REST API JSON verification via `MockMvc`, `ObjectMapper`, and `JsonPath`.

---

## :material-calendar: Week 13 Schedule

| Section / Topic | Focus Areas | Key Components / Annotations |
| :--- | :--- | :--- |
| **Section 2: JUnit 5 Review & Conditionals** | Assertions, lifecycle hooks, test ordering, conditional execution, JaCoCo | `@BeforeEach`, `@BeforeAll`, `assertAll`, `@Order`, `@EnabledOnOs` |
| **Section 3: TDD & Parameterized Matrices** | Red-Green-Refactor workflow, FizzBuzz engine, inline & external CSV tests | `@ParameterizedTest`, `@CsvSource`, `@CsvFileSource`, `@ValueSource` |
| **Section 4: Spring Boot Testing Support** | TestContext framework, `ApplicationContext` caching, prototype scope checks | `@SpringBootTest`, `@Value`, `@Autowired`, `assertNotSame` |
| **Section 5: Mocking with Mockito** | Isolating service units, stubbing, exception chains, Spring mock overrides | `@Mock`, `@InjectMocks`, `@MockitoBean`, `when().thenReturn()`, `verify()` |
| **Section 6: `ReflectionTestUtils`** | Inspecting and invoking non-public fields and methods in legacy beans | `ReflectionTestUtils.setField()`, `getField()`, `invokeMethod()` |
| **Section 7: Database Integration Testing** | Embedded H2 setup/teardown, primary key resets, SQL fixture scripts | `@TestPropertySource`, `JdbcTemplate`, `@Sql`, `@SqlGroup`, `H2` |
| **Sections 8–11: MVC Web App Testing** | In-memory `DispatcherServlet` testing, Thymeleaf views, Grades CRUD | `@AutoConfigureMockMvc`, `MockMvc`, `ModelAndViewAssert` |
| **Section 12: REST API Testing** | JSON payload serialization, path assertions, 404 exception handlers | `ObjectMapper`, `jsonPath()`, `@Transactional`, `EntityManager` |
| **Enterprise Practical Lab** | 7-suite, 47-test ApexAcademy verification pyramid | `AcademicStandingCalculator`, `AcademicLedgerService`, `MockMvc` |
| **Executive Architectural Summary** | Testing pyramid, annotation matrices, pitfalls, and CI/CD checklist | Full Week 13 reference matrix and verification checklist |

---

## :material-sitemap: Architectural Testing Pyramid

```mermaid
flowchart TD
    subgraph REST_WEB["4. Web MVC &amp; REST API Tier (MockMvc)"]
        W1["@AutoConfigureMockMvc + @Transactional<br/>ModelAndViewAssert (Thymeleaf) | ObjectMapper + jsonPath (REST JSON)"]
    end

    subgraph DB_INT["3. Database Integration Tier (H2 + JPA)"]
        D1["@TestPropertySource + H2 In-Memory DB<br/>JdbcTemplate + @SqlGroup + PK Sequence Reset"]
    end

    subgraph MOCK_TIER["2. Isolated Service Tier (Mockito &amp; Reflection)"]
        M1["@Mock / @InjectMocks / @MockitoBean / @Spy<br/>when().thenReturn() | verify() | ReflectionTestUtils"]
    end

    subgraph UNIT_TDD["1. Pure Unit &amp; TDD Tier (JUnit 5)"]
        U1["Red-Green-Refactor | assertAll | assertThrows<br/>@ParameterizedTest + @CsvFileSource"]
    end

    UNIT_TDD --> MOCK_TIER
    MOCK_TIER --> DB_INT
    DB_INT --> REST_WEB
```

---

## :material-folder-open: Week 13 Content

<div class="grid cards" markdown>

-   :material-check-decagram:{ .lg .middle } **Section 2: JUnit 5 Assertions, Lifecycle & Conditionals**

    ---

    JUnit Platform/Jupiter architecture, `Assertions` matrix (`assertAll`, `assertSame`, `assertThrows`), lifecycle hooks, `@Order`, conditional OS/JRE/env guards, and JaCoCo coverage.

    [:octicons-arrow-right-24: Read Section 2](section-2-junit5-assertions-lifecycle-conditionals.md)

-   :material-autorenew:{ .lg .middle } **Section 3: TDD & Parameterized Test Matrices**

    ---

    Red-Green-Refactor discipline applied to FizzBuzz, eliminating brittle manual loops with `@ParameterizedTest`, `@CsvSource`, and `@CsvFileSource`.

    [:octicons-arrow-right-24: Read Section 3](section-3-tdd-and-parameterized-tests.md)

-   :material-leaf:{ .lg .middle } **Section 4: Spring Boot Unit Testing Support**

    ---

    Booting and caching `ApplicationContext` via `@SpringBootTest`, resolving package mismatch traps, `@Value` binding, and asserting prototype bean identity.

    [:octicons-arrow-right-24: Read Section 4](section-4-spring-boot-unit-testing-support.md)

-   :material-test-tube:{ .lg .middle } **Section 5: Mocking with Mockito & Spring Boot**

    ---

    Isolating services from DAOs using `@Mock`, `@InjectMocks`, `@Spy`, `@MockitoBean`, chained stubbing, `doThrow`, and interaction verification.

    [:octicons-arrow-right-24: Read Section 5](section-5-mocking-with-mockito-spring-boot.md)

-   :material-wrench-cog:{ .lg .middle } **Section 6: Spring `ReflectionTestUtils`**

    ---

    Setting, reading, and invoking `private` fields and methods in legacy beans without breaking production encapsulation.

    [:octicons-arrow-right-24: Read Section 6](section-6-reflection-test-utils.md)

-   :material-database-check:{ .lg .middle } **Section 7: Database Integration Testing**

    ---

    Embedded H2 database testing with `@TestPropertySource`, `JdbcTemplate` setup/cleanup, H2 auto-increment reset (`RESTART WITH 1`), and `@Sql` / `@SqlGroup`.

    [:octicons-arrow-right-24: Read Section 7](section-7-database-integration-testing.md)

-   :material-web-check:{ .lg .middle } **Sections 8–11: Testing Spring Boot MVC Web Apps**

    ---

    In-memory `MockMvc` request dispatch, `ModelAndViewAssert` view & model verification, Student & Multi-Subject Grades TDD, and externalized SQL fixtures.

    [:octicons-arrow-right-24: Read Sections 8–11](section-8-11-testing-mvc-web-apps.md)

-   :material-api:{ .lg .middle } **Section 12: Testing Spring Boot REST APIs**

    ---

    JSON serialization with `ObjectMapper`, `jsonPath` assertions, `@Transactional` + `EntityManager` test isolation, and verifying `@ExceptionHandler` 404/400 payloads.

    [:octicons-arrow-right-24: Read Section 12](section-12-testing-spring-boot-rest-apis.md)

-   :material-flask:{ .lg .middle } **Lab Guide: ApexAcademy Full-Spectrum Testing Pyramid**

    ---

    Build a 7-suite, 47-test automated verification pyramid covering JUnit 5, TDD, Mockito, ReflectionTestUtils, H2/@Sql, MVC, and REST APIs.

    [:octicons-arrow-right-24: Open Lab Guide](lab-guide.md)

-   :material-book-open-variant:{ .lg .middle } **Week 13 Executive Summary**

    ---

    Consolidated testing pyramid reference, annotation matrices, common Spring testing pitfalls, and CI/CD verification checklist.

    [:octicons-arrow-right-24: Read Summary](summary.md)

</div>
