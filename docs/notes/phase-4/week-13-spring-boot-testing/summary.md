---
id: phase-4-week-13-summary
aliases: []
tags:
- spring-boot
- testing
- junit5
- tdd
- mockito
- reflection-test-utils
- h2
- mockmvc
- jsonpath
- summary
- phase-4
---

# Week 13 Executive Summary — Full-Spectrum Spring Boot Testing Reference

## 1. The Enterprise Spring Boot Testing Pyramid

Week 13 progresses systematically from sub-millisecond isolated unit tests up to full-stack `MockMvc` REST API integration verification:

```mermaid
flowchart TD
    subgraph L4["Layer 4: Web MVC &amp; REST API Integration (MockMvc)"]
        W["@AutoConfigureMockMvc + @Transactional + EntityManager<br/>ModelAndViewAssert (Thymeleaf) | ObjectMapper + jsonPath() (REST JSON)"]
    end

    subgraph L3["Layer 3: Database Integration (H2 + Spring Data JPA)"]
        D["@TestPropertySource + JdbcTemplate + @Sql / @SqlGroup<br/>H2 In-Memory DB + PK Sequence Reset (RESTART WITH 1)"]
    end

    subgraph L2["Layer 2: Spring TestContext, Mockito &amp; Reflection"]
        M["@SpringBootTest + @Value + ApplicationContext<br/>@Mock / @InjectMocks / @MockitoBean / @Spy | ReflectionTestUtils"]
    end

    subgraph L1["Layer 1: Pure Unit &amp; TDD (JUnit 5 Jupiter)"]
        U["Red-Green-Refactor | Assertions.* | @BeforeEach / @BeforeAll<br/>@ParameterizedTest (@CsvSource, @CsvFileSource) | Conditionals"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
```

| Pyramid Layer | Primary Annotations & Tools | Execution Speed | Container / DB Booted? | Primary Verification Scope |
| :--- | :--- | :--- | :--- | :--- |
| **1. Pure Unit & TDD** | `@Test`, `@ParameterizedTest`, `Assertions.*` | Sub-millisecond | **No** | Pure domain logic, edge cases, FizzBuzz/algorithm matrices. |
| **2. Isolated Service** | `@Mock`, `@InjectMocks`, `@Spy`, `verify()` | Milliseconds | **No** (unless `@MockitoBean`) | Service orchestration and exception handling without I/O. |
| **3. Spring IoC & Reflection** | `@SpringBootTest`, `@MockitoBean`, `ReflectionTestUtils` | Seconds (cached) | **Yes** (`ApplicationContext`) | DI wiring, `@Value` binding, bean scopes, private legacy members. |
| **4. Database Integration** | `@TestPropertySource`, `JdbcTemplate`, `@SqlGroup` | Seconds | **Yes** (Spring + H2) | Real JPA `@Entity` mappings, derived queries, cascades. |
| **5. Web MVC & REST** | `@AutoConfigureMockMvc`, `MockMvc`, `jsonPath()` | Seconds | **Yes** (In-memory `DispatcherServlet`) | HTTP routing, parameter/JSON binding, views, `404` JSON errors. |

---

## 2. Complete JUnit 5 Annotations & Assertions Master Reference

### 2.1 Lifecycle, Ordering, Parameterized & Conditional Annotations

| Category | Annotations | Key Semantics & Rules |
| :--- | :--- | :--- |
| **Lifecycle** | `@BeforeAll`, `@AfterAll`, `@BeforeEach`, `@AfterEach` | `@BeforeAll`/`@AfterAll` must be `static` under default `PER_METHOD` lifecycle; `@BeforeEach`/`@AfterEach` run per `@Test`. |
| **Display Names** | `@DisplayName`, `@DisplayNameGeneration` | Built-in generators: `Simple`, `ReplaceUnderscores`, `Standard`, `IndicativeSentences`. |
| **Ordering** | `@TestMethodOrder`, `@Order(int)` | Orderers: `OrderAnnotation`, `DisplayName`, `MethodName`, `Random`. Supports negative ints; duplicate orders fall back deterministically. |
| **Parameterized** | `@ParameterizedTest`, `@ValueSource`, `@CsvSource`, `@CsvFileSource`, `@EnumSource`, `@MethodSource` | Never combine `@Test` with `@ParameterizedTest` on the same method. Use `name = "value={0}, expected={1}"` for readable reports. |
| **Conditionals** | `@Disabled`, `@EnabledOnOs`, `@DisabledOnOs`, `@EnabledOnJre`, `@EnabledForJreRange`, `@EnabledIfSystemProperty`, `@EnabledIfEnvironmentVariable` | Keeps skipped tests visible in Surefire/CI reports with tracked reasons instead of commenting out code. |

### 2.2 Core `org.junit.jupiter.api.Assertions` API

| Assertion | Verified Contract | Key Nuance |
| :--- | :--- | :--- |
| `assertEquals` / `assertNotEquals` | Value equality (`.equals()` / primitives) | Parameter order is always `(expected, actual, optionalMessage)`. |
| `assertSame` / `assertNotSame` | Reference identity (`==`) | Essential for verifying Spring `@Scope("prototype")` distinct instances. |
| `assertNull` / `assertNotNull` | Nullability check | — |
| `assertTrue` / `assertFalse` | Boolean predicate | — |
| `assertArrayEquals` / `assertIterableEquals` / `assertLinesMatch` | Deep collection/array/line matching | `assertLinesMatch` supports regex patterns and `>>` fast-forward tokens. |
| `assertThrows` / `assertDoesNotThrow` | Exception type assertion | Returns thrown exception instance for `.getMessage()` assertions. |
| `assertTimeout` / `assertTimeoutPreemptively` | SLA duration check | `assertTimeoutPreemptively` runs on a separate thread (unsafe with `@Transactional`!). |
| `assertAll` | Grouped atomic assertions | Executes **all** lambdas even after an earlier failure. |

---

## 3. Spring TestContext, Mockito & `ReflectionTestUtils` Architecture

```mermaid
flowchart LR
    subgraph PureMockito["Pure Mockito (No Spring DI)"]
        M1["@Mock DAO"] -->|"Mockito injects"| S1["@InjectMocks Service"]
    end

    subgraph SpringMockito["Spring Context Mock Override"]
        M2["@MockitoBean DAO"] -->|"Replaces Bean in Context"| CTX["ApplicationContext"]
        R2["Real Spring Beans / @Value"] --> CTX
        CTX -->|"@Autowired"| S2["Service Under Test"]
    end
```

| Tool / Annotation | API & Usage | When to Choose |
| :--- | :--- | :--- |
| **`@Mock` + `@InjectMocks`** | `when(dao.find()).thenReturn(val); verify(dao, times(1)).find();` | Fast unit tests where the service only depends on mocked collaborators. |
| **`@MockitoBean` + `@Autowired`** | `org.springframework.test.context.bean.override.mockito.MockitoBean` | Replaces legacy `@MockBean` in Spring Boot 3.4+/4 when mixing mocks and real Spring beans. |
| **`@Spy` / `@MockitoSpyBean`** | `doReturn(val).when(spy).method();` | Wraps a real object; executes real methods unless explicitly stubbed. |
| **`doThrow(...).when(mock)`** | `doThrow(new RuntimeException()).when(dao).deleteAll();` | Mandatory syntax for stubbing exceptions on `void` methods. |
| **`ReflectionTestUtils`** | `setField(obj, "id", 1)`, `getField(obj, "id")`, `invokeMethod(obj, "fn")` | Inspect/invoke `private` members in legacy beans without breaking production encapsulation. |

---

## 4. Database Integration & `MockMvc` Web/REST Verification

### 4.1 Database Lifecycle: `JdbcTemplate` Cleanup vs. `@Transactional` Rollback

```mermaid
sequenceDiagram
    autonumber
    participant Test as Integration / MockMvc Test
    participant H2 as Embedded H2 DB (create-drop)

    Test->>H2: @BeforeEach: Seed Student (id=1) & Grades (id=1) via JdbcTemplate
    Note over Test, H2: Optional @Sql / @SqlGroup scripts execute before @Test
    Test->>H2: @Test: Service / MockMvc executes & entityManager.flush()
    alt JdbcTemplate Cleanup Mode
        Test->>H2: @AfterEach: DELETE + ALTER TABLE ... ALTER COLUMN ID RESTART WITH 1
    else @Transactional Test Mode
        Test->>H2: Spring TestContext automatically rolls back transaction
    end

```

### 4.2 MVC View Testing vs. REST JSON Testing

| Dimension | MVC Web App Tests (Sections 8–11) | REST API Tests (Section 12) |
| :--- | :--- | :--- |
| **Controller Stereotype** | `@Controller` returning Thymeleaf view names | `@RestController` returning JSON DTOs |
| **Request Payload** | `.param("firstname", "Chad")` (`@ModelAttribute` / `@RequestParam`) | `.content(objectMapper.writeValueAsString(student))` (`@RequestBody`) |
| **HTTP Verbs** | Typically `GET` / `POST` | Full REST semantics: `GET`, `POST`, `PUT`, `DELETE` |
| **Response Assertions** | `ModelAndViewAssert.assertViewName(mav, "index")` | `content().contentType(MediaType.APPLICATION_JSON)`, `jsonPath("$.id", is(1))`, `hasSize(2)` |
| **Error Verification** | View routing to `"error"` (`status().isOk()`) | `status().is4xxClientError()`, `jsonPath("$.status", is(404))` via `@ExceptionHandler` |

---

## 5. Production Testing Hints, Notes & Pitfall Safeguards

!!! warning "TestContext Caching & `@DirtiesContext`"
    Spring caches the booted `ApplicationContext` by configuration key (`classes`, `@TestPropertySource`, `@MockitoBean`). Keep configurations uniform across test classes for fast CI builds, and avoid `@DirtiesContext` unless a test mutates global singleton state.

!!! caution "H2 Auto-Increment Sequence Trap"
    `DELETE FROM table` does **not** reset primary key sequences in H2. Always pair deletions with `ALTER TABLE table ALTER COLUMN ID RESTART WITH 1` in `@AfterEach`, or annotate the test class with `@Transactional` for automatic rollback.

!!! tip "Mockito Argument Matchers & `@ParameterizedTest` Rules"
    - If any argument in a `when(...)` or `verify(...)` call uses a matcher (`any()`, `anyDouble()`), **all** arguments must use matchers (wrap literals in `eq(...)`).
    - Never place `@Test` and `@ParameterizedTest` on the same method—doing so causes JUnit to invoke the method twice and fail on parameter resolution.
    - Never wrap Spring `@Transactional` tests in `assertTimeoutPreemptively()`, because the separate timeout thread does not share the test thread's `ThreadLocal` transaction.
