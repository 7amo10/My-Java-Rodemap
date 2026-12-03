---
id: phase-4-week-13-section-5-mocking-with-mockito-spring-boot
aliases: []
tags:
- mockito
- unit-testing
- mock
- injectmocks
- mockbean
- mockitobean
- spy
- mockito-spy-bean
- verify
- argument-matchers
- phase-4
---

# Section 5: Mocking Dependencies with Mockito & Spring Boot (`@Mock`, `@InjectMocks`, `@MockitoBean`, `@Spy`)

## 1. The Architectural Problem: Isolating Business Logic from Downstream I/O

In a layered enterprise application (`Main App` $\rightarrow$ `Service` $\rightarrow$ `DAO / Repository` $\rightarrow$ `Database`), unit testing the `Service` layer presents an immediate architectural obstacle: `ApplicationService` delegates persistence calls to `ApplicationDao`.

- Executing `ApplicationService` against a live database or external REST gateway is **Integration Testing**, not **Unit Testing**.
- Live collaborators introduce slow network/disk I/O, require complex test data setup, and make rare failure modes (connection timeouts, constraint violations) difficult to reproduce deterministically.

**Mocking** solves this by replacing real collaborators with controllable, in-memory **Test Doubles** (analogous to a stand-in actor during theater rehearsals). The `Service` runs its real logic against a simulated `DAO` that returns predetermined stubbed outputs and records every invocation.

```mermaid
flowchart LR
    TEST["Test Method<br/>(Arrange -> Act -> Assert -> Verify)"] -->|"Calls"| SVC["ApplicationService<br/>(Real Business Logic)"]
    SVC -->|"Delegates to"| MOCK_DAO["ApplicationDao Test Double<br/>(@Mock / @MockitoBean)"]
    MOCK_DAO -.->|"Stubbed Response<br/>when(...).thenReturn(...)"| SVC
    TEST -->|"verify(dao, times(1))"| MOCK_DAO
```

### 1.1 Mocking Frameworks & Spring Boot Integration

While Java offers several mocking libraries (Mockito, EasyMock, JMockit), **Mockito** is the industry standard and is included transitively inside `spring-boot-starter-test` (`mockito-core` + `mockito-junit-jupiter`).

---

## 2. The Five-Step Mockito Testing Lifecycle

Every Mockito-driven unit test follows a structured five-step workflow:

1. **Create Mock:** Declare a test double for the dependency (`@Mock` or `@MockitoBean`).
2. **Inject Mock:** Wire the mock into the System Under Test (`@InjectMocks` or `@Autowired`).
3. **Set Up Expectations (Stubbing):** Program how the mock should behave (`when(...).thenReturn(...)` or `thenThrow(...)`).
4. **Execute & Assert:** Invoke the real method on the service and assert the output (`assertEquals`, `assertThrows`).
5. **Verify Interactions:** Confirm the service actually called the collaborator the expected number of times (`verify(mock, times(n))`).

### 2.1 System Under Test (`ApplicationDao` & `ApplicationService`)

```java
public class ApplicationDao {
    public double addGradeResultsForSingleClass(List<Double> grades) { ... }
    public double findGradePointAverage(List<Double> grades) { ... }
    public Object checkNull(Object obj) { ... }
}

public class ApplicationService {
    @Autowired
    private ApplicationDao applicationDao;

    public double addGradeResultsForSingleClass(List<Double> grades) {
        return applicationDao.addGradeResultsForSingleClass(grades);
    }

    public double findGradePointAverage(List<Double> grades) {
        return applicationDao.findGradePointAverage(grades);
    }

    public Object checkNull(Object obj) {
        return applicationDao.checkNull(obj);
    }
}
```

### 2.2 Step-by-Step Pure Mockito Test (`@Mock` + `@InjectMocks`)

```java
import org.mockito.InjectMocks;
import org.mockito.Mock;
import static org.mockito.Mockito.*;

@SpringBootTest(classes = MvcTestingExampleApplication.class)
public class MockAnnotationTest {

    @Mock
    private ApplicationDao applicationDao;

    @InjectMocks
    private ApplicationService applicationService;

    @Autowired
    CollegeStudent studentOne;

    @Autowired
    StudentGrades studentGrades;

    @BeforeEach
    public void beforeEach() {
        studentOne.setFirstname("Eric");
        studentOne.setLastname("Roby");
        studentOne.setEmailAddress("eric.roby@luv2code_school.com");
        studentOne.setStudentGrades(studentGrades);
    }

    @DisplayName("When & Verify")
    @Test
    public void assertEqualsTestAddGrades() {
        // 3. Set up expectation
        when(applicationDao.addGradeResultsForSingleClass(
                studentGrades.getMathGradeResults())).thenReturn(100.00);

        // 4. Execute & Assert
        assertEquals(100.0, applicationService.addGradeResultsForSingleClass(
                studentOne.getStudentGrades().getMathGradeResults()));

        // 5. Verify collaborator interaction count
        verify(applicationDao).addGradeResultsForSingleClass(studentGrades.getMathGradeResults());
        verify(applicationDao, times(1))
                .addGradeResultsForSingleClass(studentGrades.getMathGradeResults());
    }
}
```

---

## 3. Pure Mockito (`@Mock` + `@InjectMocks`) vs. Spring Context (`@MockitoBean` + `@Autowired`)

### 3.1 The Critical `@InjectMocks` Limitation

`@InjectMocks` is a pure Mockito annotation—it operates **outside** the Spring IoC container and **only injects fields annotated with `@Mock` or `@Spy`**. If `ApplicationService` depends on both a mocked `ApplicationDao` **and** a real Spring-managed bean (such as a `Validator`, `PasswordEncoder`, or `Environment`), `@InjectMocks` leaves the real Spring dependencies `null`.

### 3.2 The Spring Boot Solution: `@MockitoBean` + `@Autowired`

`@MockitoBean` (introduced in Spring Boot 3.4 / Spring Boot 4 to replace deprecated `@MockBean`) bridges Mockito and the Spring `ApplicationContext`:

1. Creates a Mockito mock (identical to `@Mock`).
2. Registers that mock inside the Spring `ApplicationContext`, **replacing any existing bean** of the same type.
3. Allows the System Under Test (`ApplicationService`) to be injected normally with `@Autowired`, receiving **both** mocked collaborators and real Spring beans seamlessly.

```mermaid
flowchart TD
    subgraph PureMockito["Approach A: Pure Mockito (@Mock + @InjectMocks)"]
        direction TB
        PM_M["@Mock ApplicationDao"] -->|"Injected by Mockito"| PM_S["@InjectMocks ApplicationService"]
        PM_R["Real Spring Bean (e.g. Validator)"] -.->|"NOT INJECTED (Null!)"| PM_S
    end

    subgraph SpringMock["Approach B: Spring Boot (@MockitoBean + @Autowired)"]
        direction TB
        SB_M["@MockitoBean ApplicationDao"] -->|"Replaces Bean in ApplicationContext"| CTX["Spring ApplicationContext"]
        SB_R["Real Spring Bean"] --> CTX
        CTX -->|"@Autowired injects ALL dependencies"| SB_S["@Autowired ApplicationService"]
    end
```

| Architectural Dimension | `@Mock` + `@InjectMocks` | `@MockitoBean` + `@Autowired` |
| :--- | :--- | :--- |
| **Spring Container Required?** | **No** (can run with `@ExtendWith(MockitoExtension.class)` in <50ms). | **Yes** (requires `@SpringBootTest` or slice test). |
| **Injects Real Spring Beans?** | **No**—only `@Mock` and `@Spy` fields. | **Yes**—full Spring DI wiring across mocks and real beans. |
| **Context Cache Impact** | Zero impact on Spring TestContext cache. | Each unique `@MockitoBean` set creates a distinct cached `ApplicationContext`. |
| **Spring Boot 3.4+ / 4 Package** | `org.mockito.*` | `org.springframework.test.context.bean.override.mockito.MockitoBean` |

### 3.3 Complete `@MockitoBean` Test Example

```java
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.beans.factory.annotation.Autowired;

@SpringBootTest(classes = MvcTestingExampleApplication.class)
public class MockAnnotationTest {

    @Autowired
    ApplicationContext context;

    @Autowired
    CollegeStudent studentOne;

    @Autowired
    StudentGrades studentGrades;

    @MockitoBean
    private ApplicationDao applicationDao;

    @Autowired
    private ApplicationService applicationService;

    @DisplayName("Find Gpa")
    @Test
    public void assertEqualsTestFindGpa() {
        when(applicationDao.findGradePointAverage(studentGrades.getMathGradeResults()))
                .thenReturn(88.31);
        assertEquals(88.31, applicationService.findGradePointAverage(
                studentOne.getStudentGrades().getMathGradeResults()));
    }
}
```

---

## 4. Exception Stubbing & Chained Consecutive Calls

### 4.1 Stubbing Exceptions (`thenThrow` vs. `doThrow`)

- **Non-`void` Methods (`when(...).thenThrow(...)`):**
  ```java
  @DisplayName("Throw an Exception")
  @Test
  public void throwAnException() {
      CollegeStudent nullStudent = (CollegeStudent) context.getBean("collegeStudent");

      when(applicationDao.checkNull(nullStudent))
              .thenThrow(new RuntimeException());

      assertThrows(RuntimeException.class, () -> {
          applicationService.checkNull(nullStudent);
      });
  }
  ```
- **`void` Methods (`doThrow(...).when(...)`):** Because `void` methods cannot be passed inside `when(...)`, invert the syntax:
  ```java
  doThrow(new RuntimeException("DB write failed"))
          .when(applicationDao).deleteAll();
  ```

### 4.2 Consecutive Call Stubbing

Mockito allows chaining multiple outcomes for successive invocations of the exact same method:

```java
@DisplayName("Multiple Stubbing")
@Test
public void stubbingConsecutiveCalls() {
    CollegeStudent nullStudent = (CollegeStudent) context.getBean("collegeStudent");

    when(applicationDao.checkNull(nullStudent))
            .thenThrow(new RuntimeException())
            .thenReturn("Do not throw exception second time");

    // 1st call throws RuntimeException
    assertThrows(RuntimeException.class, () -> {
        applicationService.checkNull(nullStudent);
    });

    // 2nd call returns the stubbed String
    assertEquals("Do not throw exception second time",
            applicationService.checkNull(nullStudent));

    verify(applicationDao, times(2)).checkNull(nullStudent);
}
```

---

## 5. Advanced Mockito Tools: `@Spy`, Verification Modes & Argument Matchers

### 5.1 `@Mock` vs. `@Spy` (`@MockitoSpyBean`)

| Test Double | Behavior on Non-Stubbed Methods | Safe Stubbing Syntax |
| :--- | :--- | :--- |
| **`@Mock` / `@MockitoBean`** | Returns smart defaults (`0`, `false`, `null`, empty collection). | `when(mock.method()).thenReturn(val)` |
| **`@Spy` / `@MockitoSpyBean`** | Executes the **real object's actual method** unless explicitly overridden. | `doReturn(val).when(spy).method()` (avoids calling real method during stubbing!) |

### 5.2 Interaction Verification Modes

- `verify(dao).method(arg)` — Shorthand for `times(1)`.
- `verify(dao, times(2)).method(arg)` — Exact call count.
- `verify(dao, never()).delete(arg)` — Asserts method was **never** invoked (critical for guard-clause tests).
- `verify(dao, atLeastOnce()).save(arg)` / `atMost(3)`.
- `verifyNoMoreInteractions(dao)` — Ensures no unexpected extra calls occurred.

### 5.3 Argument Matchers Rule

When stubbing or verifying with flexible matchers (`any()`, `anyString()`, `anyList()`), **all** arguments in that call must be matchers—never mix raw literals with matchers:

```java
// INVALID: Throws InvalidUseOfMatchersException
when(gradeService.createGrade(anyDouble(), 1, "math")).thenReturn(true);

// VALID: Wrap literals in eq(...)
when(gradeService.createGrade(anyDouble(), eq(1), eq("math"))).thenReturn(true);
```
