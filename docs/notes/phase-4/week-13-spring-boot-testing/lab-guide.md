---
id: phase-4-week-13-lab-guide
aliases: []
tags:
- spring-boot
- testing
- lab-guide
- junit5
- tdd
- mockito
- mockmvc
- phase-4
---

# Week 13 Lab Guide — Full-Spectrum Spring Boot Unit, TDD, Mockito & REST Testing

**GitHub Lab Repository:** [:material-github: 7amo10/Spring-Labs — Week-13-Spring-Boot-Unit-Testing-TDD-Mockito-REST](https://github.com/7amo10/Spring-Labs/tree/main/Week-13-Spring-Boot-Unit-Testing-TDD-Mockito-REST)

---

## 1. Lab Objective

Construct an enterprise Academic Ledger & Grading Engine (**ApexAcademy**) using **Spring Boot 4** and build a **7-suite, 47-test automated verification pyramid**. Master JUnit 5 lifecycle hooks and assertions, strict Red-Green-Refactor Test-Driven Development (TDD) with CSV-driven `@ParameterizedTest` matrices, Spring TestContext prototype scope validation, Mockito test double isolation (`@Mock`, `@InjectMocks`, `@Spy`), private member inspection via `ReflectionTestUtils`, embedded H2 database integration with `@SqlGroup` and `@Transactional` rollbacks, Spring MVC `ModelAndViewAssert`, and REST API JSON verification using `MockMvc` and `jsonPath`.

---

## 2. Multi-Layer Spring Boot Testing Architecture

```mermaid
flowchart LR
    UNIT["UNIT &amp; TDD LAYER<br/>AcademicStandingCalculator<br/>JUnit 5 + @CsvFileSource"] -->|"Pure Logic"| MOCK["MOCKITO &amp; REFLECTION<br/>@Mock + @InjectMocks + @Spy<br/>ReflectionTestUtils"]
    MOCK -->|"Real JPA"| DB["H2 DATABASE LAYER<br/>@TestPropertySource + H2<br/>JdbcTemplate + @SqlGroup + @Transactional"]
    DB -->|"End-to-End HTTP"| WEB["MVC &amp; REST API LAYER (MockMvc)<br/>ModelAndViewAssert (Thymeleaf)<br/>ObjectMapper + jsonPath() + 404 Handler"]
```

---

## 3. Architectural Testing Pyramid & Component Matrix

| Test Suite Class | Testing Layer | Primary Frameworks & Verified Responsibilities |
| :--- | :--- | :--- |
| **`AcademicStandingCalculatorTest`** | Unit & TDD | JUnit 5 assertions, lifecycle hooks, `assertAll`, timeouts, and CSV-backed `@ParameterizedTest`. |
| **`ConditionalExecutionTest`** | Environment Guards | `@Disabled`, `@EnabledOnOs`, environment variable and system property conditional test filtering. |
| **`SpringContextAndReflectionTest`** | IoC & Reflection | `@SpringBootTest`, `@Value`, prototype scope checks, and `ReflectionTestUtils` private member access. |
| **`AcademicLedgerServiceMockTest`** | Isolated Service Unit | Pure Mockito (`@Mock`, `@Spy`, `@InjectMocks`), stubbing, `doThrow`, and `verify(..., times(1))`. |
| **`AcademicLedgerServiceIntegrationTest`** | Database Integration | H2 embedded DB, `@TestPropertySource`, `JdbcTemplate`, `@SqlGroup`/`@SqlConfig`, and `@Transactional`. |
| **`AcademicPortalMvcControllerTest`** | Web MVC View Tier | `MockMvc` form submission, `ModelAndViewAssert` view name and model attribute assertions. |
| **`AcademicLedgerRestControllerTest`** | REST API Integration | `@AutoConfigureMockMvc`, `ObjectMapper`, `jsonPath`, and `@RestControllerAdvice` 404 error payloads. |

---

## 4. Step-by-Step Implementation Flow

1. **Dependencies & Test Starters Setup:** Configure `pom.xml` with `spring-boot-starter-webmvc`, `spring-boot-starter-thymeleaf`, `spring-boot-starter-data-jpa`, H2 database, and `spring-boot-starter-test`.
2. **TDD Domain Calculator & Legacy Formatter:** Build `AcademicStandingCalculator` via Red-Green-Refactor and create `LegacyTranscriptFormatter` with private members for reflection testing.
3. **Relational Entities & Repositories:** Implement `Scholar` (prototype-scoped), `CalculusScore`, `PhysicsScore`, `LiteratureScore`, and Spring Data JPA repositories.
4. **Service Tier & Global Exception Handler:** Implement `AcademicLedgerService` and `GlobalLedgerExceptionHandler` emitting structured 404/400 JSON error responses.
5. **REST & MVC Controllers:** Expose `/api/v1/ledger/**` JSON endpoints and `/portal/**` Thymeleaf controllers for dual-mode web testing.
6. **Multi-Layer Test Harness Execution:** Author all 7 test classes and run `mvn clean test` to verify all 47 tests pass across unit, mock, DB integration, MVC, and REST layers.

---

## 5. Verification & Empirical Validation Matrix

Execute the complete test suite from the repository root:

```bash
mvn -f Spring-Labs/Week-13-Spring-Boot-Unit-Testing-TDD-Mockito-REST/pom.xml clean test
```

| Test Suite | Test Count | Verified Architectural Behavior |
| :--- | :--- | :--- |
| `AcademicStandingCalculatorTest` | 22 | Assertions, lifecycle, timeouts, inline & CSV file TDD. |
| `ConditionalExecutionTest` | 5 (4 skipped) | Linux OS check passes; Windows/Mac/env/sys-prop skipped. |
| `SpringContextAndReflectionTest` | 3 | `@Value`, prototype identity, `ReflectionTestUtils`. |
| `AcademicLedgerServiceMockTest` | 3 | `@Mock` repositories, `doThrow`, `verify` counts. |
| `AcademicLedgerServiceIntegrationTest` | 4 | H2 CRUD, score bounds, cascade delete, `@SqlGroup`. |
| `AcademicPortalMvcControllerTest` | 3 | Thymeleaf view names & model attributes via `MockMvc`. |
| `AcademicLedgerRestControllerTest` | 7 | REST JSON `GET`/`POST`/`DELETE`, `jsonPath`, 404 handler. |
