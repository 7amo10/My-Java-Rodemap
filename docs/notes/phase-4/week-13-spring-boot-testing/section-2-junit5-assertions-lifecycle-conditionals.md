---
id: phase-4-week-13-section-2-junit5-assertions-lifecycle-conditionals
aliases: []
tags:
- junit5
- unit-testing
- assertions
- lifecycle
- display-name
- test-ordering
- conditional-testing
- jacoco
- surefire
- phase-4
---

# Section 2: JUnit 5 Architecture, Assertions, Lifecycle, Ordering & Conditional Execution

## 1. Automated Unit Testing Foundations & JUnit 5 Architecture

Manual testing—launching the application, submitting inputs manually, and inspecting console logs—breaks down rapidly in enterprise systems:

- **Non-Reproducible:** Human steps are error-prone and inconsistent across runs.
- **Zero Regression Safety:** Every refactoring or feature change requires re-testing every legacy path by hand.
- **No Automation:** Cannot be gated inside CI/CD pipelines (`mvn test` / GitHub Actions).

**Unit Testing** verifies an individual unit of code (a class or method) in isolation by supplying fixed inputs and asserting expected outputs—including edge cases such as `null`, zero, negative values, and boundary conditions (e.g., `StringUtils.capitalize(null)`).

### 1.1 Modular JUnit 5 Architecture

Unlike monolithic JUnit 4, **JUnit 5** is composed of three distinct sub-projects:

```mermaid
flowchart TD
    IDE["Maven Surefire / Gradle / IntelliJ Runner"] --> PLAT["JUnit Platform<br/>(Launcher + TestEngine SPI)"]
    PLAT --> JUP["JUnit Jupiter Engine<br/>(@Test, Assertions, @BeforeEach, Extensions)"]
    PLAT --> VIN["JUnit Vintage Engine<br/>(Backward Compatibility for JUnit 3 &amp; 4)"]
```

- **JUnit Platform:** Foundation for launching testing frameworks on the JVM; defines the `TestEngine` API used by Maven Surefire, Gradle, and IDEs.
- **JUnit Jupiter:** The modern programming and extension model (`org.junit.jupiter.api.*`) used in Spring Boot.
- **JUnit Vintage:** Compatibility engine allowing legacy JUnit 3/4 tests to run alongside JUnit 5 tests during migrations.

### 1.2 Maven Setup & Package-Mirroring Convention

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

- **Package Mirroring:** Mirror `src/main/java/com/luv2code/junitdemo` under `src/test/java/com/luv2code/junitdemo`. In JUnit 5, test classes and `@Test` methods do **not** need to be `public`—package-private visibility is idiomatic and cleaner.
- **Static Imports:** Use `import static org.junit.jupiter.api.Assertions.*;` so assertions read fluently (`assertEquals(...)` instead of `Assertions.assertEquals(...)`).

---

## 2. Complete JUnit 5 Assertions Catalog (`org.junit.jupiter.api.Assertions`)

Every JUnit 5 assertion places `(expected, actual, optionalMessage)` in that exact order—note that the optional failure message (or lazy `Supplier<String>`) is always the **last** parameter.

### 2.1 System Under Test (`DemoUtils.java`)

```java
package com.luv2code.junitdemo;

import java.util.List;

public class DemoUtils {

    private String academy = "Luv2Code Academy";
    private String academyDuplicate = academy;
    private String[] firstThreeLettersOfAlphabet = {"A", "B", "C"};
    private List<String> academyInList = List.of("luv", "2", "code");

    public List<String> getAcademyInList() { return academyInList; }
    public String getAcademy() { return academy; }
    public String getAcademyDuplicate() { return academyDuplicate; }
    public String[] getFirstThreeLettersOfAlphabet() { return firstThreeLettersOfAlphabet; }

    public int add(int a, int b) { return a + b; }
    public int multiply(int a, int b) { return a * b; }

    public Object checkNull(Object obj) {
        return (obj != null) ? obj : null;
    }

    public Boolean isGreater(int n1, int n2) {
        return n1 > n2;
    }

    public String throwException(int a) throws Exception {
        if (a < 0) {
            throw new Exception("Value should be greater than or equal to 0");
        }
        return "Value is greater than or equal to 0";
    }

    public void checkTimeout() throws InterruptedException {
        Thread.sleep(2000);
    }
}
```

### 2.2 Comprehensive Assertion Reference Matrix

| Assertion Method | Semantics & Internal Verification | Example (`DemoUtilsTest.java`) |
| :--- | :--- | :--- |
| `assertEquals` / `assertNotEquals` | Value equality via `.equals()` or primitive comparison. | `assertEquals(6, demoUtils.add(2, 4), "2+4 must be 6");` |
| `assertNull` / `assertNotNull` | Checks whether object reference is `null` or non-`null`. | `assertNull(demoUtils.checkNull(null), "Object should be null");` |
| `assertSame` / `assertNotSame` | Reference identity (`==`), checking whether two variables point to the **exact same object on the heap**. | `assertSame(demoUtils.getAcademy(), demoUtils.getAcademyDuplicate());` |
| `assertTrue` / `assertFalse` | Evaluates boolean condition (`true` / `false`). | `assertTrue(demoUtils.isGreater(10, 5));` |
| `assertArrayEquals` | Deep element-by-element equality and length check for arrays. | `assertArrayEquals(new String[]{"A","B","C"}, demoUtils.getFirstThreeLettersOfAlphabet());` |
| `assertIterableEquals` | Deep element-by-element equality across any `Iterable` (`List`, `Set`, etc.). | `assertIterableEquals(List.of("luv","2","code"), demoUtils.getAcademyInList());` |
| `assertLinesMatch` | Line-by-line string list comparison supporting regex patterns and fast-forward markers (`>>`). | `assertLinesMatch(List.of("luv","2","code"), demoUtils.getAcademyInList());` |
| `assertThrows` / `assertDoesNotThrow` | Verifies exact exception type thrown (and returns the thrown exception for message assertions). | `assertThrows(Exception.class, () -> demoUtils.throwException(-1));` |
| `assertTimeout` / `assertTimeoutPreemptively` | Enforces maximum execution SLA (`Duration`). | `assertTimeoutPreemptively(Duration.ofSeconds(3), () -> demoUtils.checkTimeout());` |
| `assertAll` | Executes **all** grouped assertion lambdas even if an earlier one fails, reporting every failure together. | `assertAll("Checks", () -> assertEquals(...), () -> assertTrue(...));` |

!!! warning "`assertTimeout` vs. `assertTimeoutPreemptively` Thread Semantics"
    - `assertTimeout(Duration, Executable)` runs on the **calling test thread** and waits for completion before reporting a timeout failure.
    - `assertTimeoutPreemptively(Duration, Executable)` spawns a **separate worker thread** and aborts immediately when the `Duration` expires. Do **not** use `assertTimeoutPreemptively` around Spring `@Transactional` methods, because Spring binds database transactions to `ThreadLocal` on the test thread.

---

## 3. JUnit 5 Test Lifecycle Architecture

By default (`TestInstance.Lifecycle.PER_METHOD`), JUnit Jupiter instantiates a **brand-new instance of the test class** for every `@Test` method so instance fields cannot leak state between tests.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as JUnit Jupiter Engine
    participant Cls as DemoUtilsTest Class
    participant T1 as Fresh Instance #1
    participant T2 as Fresh Instance #2

    Engine->>Cls: @BeforeAll static setupBeforeAll()
    Engine->>T1: Instantiate DemoUtilsTest
    Engine->>T1: @BeforeEach setupBeforeEach()
    Engine->>T1: @Test testEqualsAndNotEquals()
    Engine->>T1: @AfterEach tearDownAfterEach()
    Engine->>T2: Instantiate DemoUtilsTest
    Engine->>T2: @BeforeEach setupBeforeEach()
    Engine->>T2: @Test testMultiply()
    Engine->>T2: @AfterEach tearDownAfterEach()
    Engine->>Cls: @AfterAll static tearDownAfterAll()
```

### 3.1 Lifecycle Annotations Reference

| Annotation | Method Signature Rule | Frequency | Typical Usage |
| :--- | :--- | :--- | :--- |
| **`@BeforeAll`** | Must be `static` (unless `@TestInstance(Lifecycle.PER_CLASS)`). | **Once** before all tests in class. | Expensive one-time setup (shared `MockHttpServletRequest`, Docker/DB connection). |
| **`@BeforeEach`** | Non-static instance method. | Before **every** `@Test` method. | Re-create fresh `demoUtils = new DemoUtils();` or seed test rows. |
| **`@AfterEach`** | Non-static instance method. | After **every** `@Test` method. | Clean up database rows, reset mocks, release temp files. |
| **`@AfterAll`** | Must be `static` (unless `PER_CLASS`). | **Once** after all tests finish. | Close shared pools, shut down external test containers. |

---

## 4. Custom Display Names & Display Name Generators

### 4.1 Explicit `@DisplayName`
`@DisplayName("Equals and Not Equals")` overrides the raw Java method name in IDE runners and Surefire HTML reports, allowing spaces and punctuation.

### 4.2 Class-Wide `@DisplayNameGeneration`

Instead of annotating every method manually, `@DisplayNameGeneration(...)` formats method names automatically:

| Generator Class | Input Method Name | Generated Report Name |
| :--- | :--- | :--- |
| `DisplayNameGenerator.Standard.class` | `testEqualsAndNotEquals()` | `testEqualsAndNotEquals()` |
| `DisplayNameGenerator.Simple.class` | `testEqualsAndNotEquals()` | `testEqualsAndNotEquals` (strips trailing `()`) |
| `DisplayNameGenerator.ReplaceUnderscores.class` | `test_equals_and_not_equals()` | `test equals and not equals` |
| `DisplayNameGenerator.IndicativeSentences.class` | `testEqualsAndNotEquals()` | `DemoUtilsTest, testEqualsAndNotEquals()` |

Note that an explicit `@DisplayName` on a method always takes precedence over `@DisplayNameGeneration`.

---

## 5. Deterministic Test Ordering (`@TestMethodOrder` & `@Order`)

By design, unit tests should be **completely independent** and pass in any execution order. However, when generating structured reports or modeling sequential integration workflows, JUnit 5 provides `@TestMethodOrder` with four built-in `MethodOrderer` strategies:

| `MethodOrderer` Strategy | Sorting Behavior |
| :--- | :--- |
| `MethodOrderer.DisplayName.class` | Sorts alphanumerically by `@DisplayName` (or generated display name). |
| `MethodOrderer.MethodName.class` | Sorts alphanumerically by Java method name. |
| `MethodOrderer.Random.class` | Executes tests in pseudo-random order to uncover hidden shared-state bugs. |
| `MethodOrderer.OrderAnnotation.class` | Sorts by explicit `@Order(int)` values (lowest integer executes first). |

### 5.1 `@Order` Rules: Negative Numbers & Duplicate Values

```java
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class DemoUtilsTest {

    @Test
    @Order(-1)
    void runsFirst() { ... }

    @Test
    @Order(0)
    void runsSecond() { ... }

    @Test
    @Order(1)
    void runsThird() { ... }

    @Test
    @Order(50)
    void runsLast() { ... }
}
```

- **Negative Numbers:** `@Order` accepts any signed `int` (negative integers execute before `0` and positive integers).
- **Duplicate `@Order` Values:** If two methods share the same `@Order` number, JUnit falls back to a deterministic tie-breaking algorithm based on method signature hashes.
- **Class-Level Ordering:** Multi-class suites can also be ordered via `@TestClassOrder(ClassOrderer.OrderAnnotation.class)` or configured globally in `junit-platform.properties`.

---

## 6. Conditional Test Execution (`ConditionalTest.java`)

Commenting out failing or environment-specific tests removes them from CI visibility and makes them easy to forget. JUnit 5 provides declarative conditional annotations so skipped tests remain **explicitly tracked** in reports with documented reasons:

```java
class ConditionalTest {

    @Test
    @Disabled("Don't run until JIRA #123 is resolved")
    void basicTest() { }

    @Test
    @EnabledOnOs(OS.WINDOWS)
    void testForWindowsOnly() { }

    @Test
    @EnabledOnOs({OS.MAC, OS.LINUX})
    void testForMacAndLinuxOnly() { }

    @Test
    @EnabledOnJre(JRE.JAVA_17)
    void testOnlyForJava17() { }

    @Test
    @EnabledForJreRange(min = JRE.JAVA_13, max = JRE.JAVA_21)
    void testOnlyForJavaRange() { }

    @Test
    @EnabledIfEnvironmentVariable(named = "LUV2CODE_ENV", matches = "DEV")
    void testOnlyForDevEnvironment() { }

    @Test
    @EnabledIfSystemProperty(named = "LUV2CODE_SYS_PROP", matches = "CI_CD_DEPLOY")
    void testOnlyForSystemProperty() { }
}
```

| Condition Category | Available Annotations | Example Use Case |
| :--- | :--- | :--- |
| **Manual Quarantine** | `@Disabled("JIRA #123")` | Temporarily skip a known-broken test while tracking the ticket. |
| **Operating System** | `@EnabledOnOs`, `@DisabledOnOs` | Gate OS-specific shell or filesystem tests (`OS.LINUX`, `OS.WINDOWS`, `OS.MAC`). |
| **Java Runtime** | `@EnabledOnJre`, `@DisabledOnJre`, `@EnabledForJreRange` | Restrict tests requiring specific JDK versions (`JRE.JAVA_17`, `min`/`max` ranges). |
| **System Properties** | `@EnabledIfSystemProperty`, `@DisabledIfSystemProperty` | Run only when `-DLUV2CODE_SYS_PROP=CI_CD_DEPLOY` is passed to Maven/JVM. |
| **Environment Vars** | `@EnabledIfEnvironmentVariable`, `@DisabledIfEnvironmentVariable` | Run only in specific pipeline stages (`LUV2CODE_ENV=DEV`). |

---

## 7. Maven Surefire Reports & JaCoCo Code Coverage

Beyond IDE test runners, enterprise CI pipelines generate HTML test and code-coverage reports directly from Maven using `maven-surefire-plugin`, `maven-surefire-report-plugin`, `maven-site-plugin`, and `jacoco-maven-plugin`:

```xml
<reporting>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-report-plugin</artifactId>
            <version>3.6.1</version>
        </plugin>
    </plugins>
</reporting>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.6.1</version>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-site-plugin</artifactId>
            <version>3.12.1</version>
        </plugin>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.16</version>
            <executions>
                <execution>
                    <id>jacoco-prepare</id>
                    <goals><goal>prepare-agent</goal></goals>
                </execution>
                <execution>
                    <id>jacoco-report</id>
                    <phase>test</phase>
                    <goals><goal>report</goal></goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 7.1 Generating & Inspecting Reports from CLI

```bash
# 1. Execute JUnit 5 tests and generate JaCoCo bytecode coverage report
mvn clean test

# 2. Generate Maven Surefire HTML test report
mvn site
```

- **Surefire Test Report:** `target/site/surefire.html` (pass/fail counts, execution timings, skipped test reasons).
- **JaCoCo Coverage Report:** `target/site/jacoco/index.html` (line, instruction, and branch coverage per package/class/method, highlighting uncovered methods like `multiply()` in red and partially covered branches in yellow).
