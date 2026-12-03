---
id: phase-4-week-13-section-4-spring-boot-unit-testing-support
aliases: []
tags:
- spring-boot-test
- spring-test-context
- application-context
- prototype-scope
- value-injection
- dependency-tree
- dirties-context
- phase-4
---

# Section 4: Spring Boot Unit Testing Support & TestContext Internals

## 1. Bridging JUnit 5 and the Spring IoC Container

Plain JUnit 5 tests execute outside the Spring IoC container—meaning `@Autowired`, `@Value`, `@Component`, `@Bean`, and `@Scope` have no effect. To test Spring-managed beans, property binding, and dependency wiring, we need Spring Boot's **TestContext Framework** (`SpringExtension` + `@SpringBootTest`).

### 1.1 `spring-boot-starter-test` & Transitive Dependency Tree

Adding a single starter to `pom.xml` brings in the entire Spring testing ecosystem:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Running `mvn dependency:tree` reveals that `spring-boot-starter-test` transitively provides JUnit 5 (`junit-jupiter-api`, `junit-jupiter-params`, `junit-jupiter-engine`), **Mockito**, **AssertJ**, **Hamcrest**, **JSONassert**, **JsonPath**, and **Spring Test** (`MockMvc`, `ReflectionTestUtils`):

```text
[INFO] \- org.springframework.boot:spring-boot-starter-test:jar:3.4.0:test
[INFO]    +- org.springframework.boot:spring-boot-test:jar:3.4.0:test
[INFO]    +- org.springframework.boot:spring-boot-test-autoconfigure:jar:3.4.0:test
[INFO]    +- com.jayway.jsonpath:json-path:jar:2.9.0:test
[INFO]    +- org.assertj:assertj-core:jar:3.26.3:test
[INFO]    +- org.junit.jupiter:junit-jupiter:jar:5.11.3:test
[INFO]    |  +- org.junit.jupiter:junit-jupiter-api:jar:5.11.3:test
[INFO]    |  +- org.junit.jupiter:junit-jupiter-params:jar:5.11.3:test
[INFO]    |  \- org.junit.jupiter:junit-jupiter-engine:jar:5.11.3:test
[INFO]    +- org.mockito:mockito-core:jar:5.14.2:test
[INFO]    +- org.mockito:mockito-junit-jupiter:jar:5.14.2:test
[INFO]    \- org.springframework:spring-test:jar:6.2.0:test
```

```mermaid
flowchart LR
    JUNIT["JUnit 5 Runner"] -->|"SpringExtension"| TC["Spring TestContext Framework"]
    TC -->|"Boots &amp; Caches"| CTX["Spring ApplicationContext"]
    CTX -->|"@Autowired"| BEANS["@Component / @Bean / @Service"]
    CTX -->|"@Value"| PROPS["application.properties"]
    CTX -->|"getBean(...)"| PROTO["Prototype-Scoped Beans"]
```

---

## 2. `@SpringBootTest` Discovery & Package-Mismatch Rules

When `@SpringBootTest` starts without explicit arguments, it searches upward from the test class's package for a class annotated with `@SpringBootApplication`:

```mermaid
flowchart TD
    subgraph DefaultMatch["Case 1: Same Package Hierarchy (Auto-Discovered)"]
        direction TB
        MAIN1["src/main/java/com/luv2code/component/<br/>MvcTestingExampleApplication.java (@SpringBootApplication)"]
        TEST1["src/test/java/com/luv2code/component/<br/>ApplicationExampleTest.java (@SpringBootTest)"]
        TEST1 -->|"Upward scan finds @SpringBootApplication"| MAIN1
    end

    subgraph Mismatch["Case 2: Sibling Package (Explicit classes= Required)"]
        direction TB
        MAIN2["src/main/java/com/luv2code/component/<br/>MvcTestingExampleApplication.java"]
        TEST2["src/test/java/com/luv2code/test/<br/>ApplicationExampleTest.java"]
        TEST2 -->|"Upward scan stops at com.luv2code<br/>Fails unless classes= is specified!"| MAIN2
    end
```

- **Implicit Discovery:** If your test lives in `com.luv2code.component` (or a sub-package), `@SpringBootTest` needs zero arguments.
- **Sibling Package Fix:** Because `ApplicationExampleTest` lives in `com.luv2code.test` while `MvcTestingExampleApplication` lives in `com.luv2code.component`, `@SpringBootTest` must reference the main class explicitly:

```java
@SpringBootTest(classes = MvcTestingExampleApplication.class)
public class ApplicationExampleTest {
    ...
}
```

---

## 3. Sample Domain Setup (`MvcTestingExampleApplication` & `application.properties`)

The main application defines a **prototype-scoped** `CollegeStudent` bean (`@Scope("prototype")`), while `StudentGrades` is a singleton `@Component`:

```java
package com.luv2code.component;

import com.luv2code.component.models.CollegeStudent;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Scope;

@SpringBootApplication
public class MvcTestingExampleApplication {

    public static void main(String[] args) {
        SpringApplication.run(MvcTestingExampleApplication.class, args);
    }

    @Bean(name = "collegeStudent")
    @Scope(value = "prototype")
    public CollegeStudent getCollegeStudent() {
        return new CollegeStudent();
    }
}
```

And `src/main/resources/application.properties` supplies metadata injected via `@Value`:

```properties
info.school.name=luv2code
info.app.name=My Super Cool Gradebook
info.app.description=a fun way to track student grades!
info.app.version=1.0.0
```

---

## 4. Complete Spring Boot Test Walkthrough (`ApplicationExampleTest.java`)

```java
package com.luv2code.test;

import com.luv2code.component.MvcTestingExampleApplication;
import com.luv2code.component.models.CollegeStudent;
import com.luv2code.component.models.StudentGrades;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.ApplicationContext;

import java.util.ArrayList;
import java.util.Arrays;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest(classes = MvcTestingExampleApplication.class)
public class ApplicationExampleTest {

    private static int count = 0;

    @Value("${info.app.name}")
    private String appInfo;

    @Value("${info.app.description}")
    private String appDescription;

    @Value("${info.app.version}")
    private String appVersion;

    @Value("${info.school.name}")
    private String schoolName;

    @Autowired
    CollegeStudent student;

    @Autowired
    StudentGrades studentGrades;

    @Autowired
    ApplicationContext applicationContext;

    @BeforeEach
    public void beforeEach() {
        count = count + 1;
        System.out.println("Testing: " + appInfo + " which is " + appDescription +
                " version " + appVersion + ". Execution of test method " + count);
        student.setFirstname("Eric");
        student.setLastname("Richard");
        student.setEmailAddress("eric.richard@luv2code_school.com");
        studentGrades.setMathGradeResults(new ArrayList<>(Arrays.asList(100.0, 85.0, 76.50, 91.75)));
        student.setStudentGrades(studentGrades);
    }

    @DisplayName("Add grade results for student grades")
    @Test
    public void addResultsForStudentGrades() {
        assertEquals(353.25, studentGrades.addGradeResultsForSingleClass(
                student.getStudentGrades().getMathGradeResults()));
    }

    @DisplayName("Add grade results for student grades not equal")
    @Test
    public void addGradeResultsForStudentGradesAssertNotEqual() {
        assertNotEquals(0, studentGrades.addGradeResultsForSingleClass(
                student.getStudentGrades().getMathGradeResults()));
    }

    @DisplayName("Is grade greater")
    @Test
    public void isGradeGreaterStudentGrades() {
        assertTrue(studentGrades.isGradeGreater(90, 75), "failure - should be true");
    }

    @DisplayName("Is grade greater false")
    @Test
    public void isGradeGreaterStudentGradesAssertFalse() {
        assertFalse(studentGrades.isGradeGreater(89, 92), "failure - should be false");
    }

    @DisplayName("Check Null for student grades")
    @Test
    public void checkNullForStudentGrades() {
        assertNotNull(studentGrades.checkNull(student.getStudentGrades().getMathGradeResults()),
                "Object should not be null");
    }

    @DisplayName("Create student without grade init")
    @Test
    public void createStudentWithoutGradesInit() {
        CollegeStudent studentTwo = applicationContext.getBean("collegeStudent", CollegeStudent.class);
        studentTwo.setFirstname("Eric");
        studentTwo.setLastname("Richard");
        studentTwo.setEmailAddress("eric.richard@luv2code_school.com");
        assertNotNull(studentTwo.getFirstname());
        assertNotNull(studentTwo.getLastname());
        assertNotNull(studentTwo.getEmailAddress());
        assertNull(studentGrades.checkNull(studentTwo.getStudentGrades()));
    }

    @DisplayName("Verify students are prototypes")
    @Test
    public void verifyStudentsArePrototypes() {
        CollegeStudent studentTwo = applicationContext.getBean("collegeStudent", CollegeStudent.class);
        assertNotSame(student, studentTwo);
    }

    @DisplayName("Find Grade Point Average")
    @Test
    public void findGradePointAverage() {
        assertAll("Testing all assertEquals",
                () -> assertEquals(353.25, studentGrades.addGradeResultsForSingleClass(
                        student.getStudentGrades().getMathGradeResults())),
                () -> assertEquals(88.31, studentGrades.findGradePointAverage(
                        student.getStudentGrades().getMathGradeResults()))
        );
    }
}
```

### 4.1 Key Verification Mechanics

1. **`@Value` Property Injection:** Binds values directly from `application.properties` (or `@TestPropertySource` overrides) into test fields.
2. **Direct `ApplicationContext` Lookup:** Calling `applicationContext.getBean("collegeStudent", CollegeStudent.class)` retrieves a brand-new `CollegeStudent` instance with `studentGrades == null`, verified by `assertNull(studentGrades.checkNull(studentTwo.getStudentGrades()))`.
3. **Prototype Scope Proof (`assertNotSame`):** `assertNotSame(student, studentTwo)` proves that Spring's `@Scope("prototype")` creates a distinct heap instance rather than returning the `@Autowired` singleton-like reference.

---

## 5. TestContext Caching & Performance Best Practices

!!! tip "How Spring TestContext Caching Works"
    Booting an entire Spring `ApplicationContext` for every test class would make CI builds painfully slow. Spring's TestContext Framework maintains a static context cache keyed by configuration attributes (`classes`, `@ActiveProfiles`, `@TestPropertySource`, `@MockitoBean`).

    - Test classes sharing identical configuration **reuse the exact same `ApplicationContext`** in milliseconds.
    - Avoid `@DirtiesContext` unless a test genuinely corrupts global singleton state, because `@DirtiesContext` forces Spring to tear down and rebuild the entire container.
