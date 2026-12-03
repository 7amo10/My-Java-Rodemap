---
id: phase-4-week-13-section-3-tdd-and-parameterized-tests
aliases: []
tags:
- tdd
- red-green-refactor
- parameterized-test
- csv-source
- csv-file-source
- fizzbuzz
- junit5
- phase-4
---

# Section 3: Test-Driven Development (TDD) & Parameterized Test Matrices

## 1. The Test-Driven Development (TDD) Discipline

Traditional development follows a **Design $\rightarrow$ Code $\rightarrow$ Test** sequence, where tests are often rushed or omitted after implementation. **Test-Driven Development (TDD)** inverts this workflow into tight, incremental **Red-Green-Refactor** cycles:

```mermaid
flowchart LR
    RED["1. RED<br/>Write a minimal failing test<br/>for the next requirement"] --> GREEN["2. GREEN<br/>Write the simplest production code<br/>to make the test pass"]
    GREEN --> REFACTOR["3. REFACTOR<br/>Improve design &amp; remove duplication<br/>while tests stay green"]
    REFACTOR -->|"Next Edge Case"| RED
```

### 1.1 Architectural Benefits of TDD

1. **Executable Specification:** Tests form an up-to-date, runnable task list of exact business rules and boundary conditions.
2. **Early Edge-Case Discovery:** Writing tests first forces you to think through `null`, zero, negative, and boundary inputs before writing implementation logic.
3. **Fearless Refactoring:** A comprehensive suite gives engineers confidence to optimize or restructure internals knowing any regression fails immediately.
4. **Cleaner API Design:** Because the test is the *first consumer* of your class, awkward constructors or tight coupling become painful immediately and are designed out early.

---

## 2. Applying TDD Step-by-Step: The FizzBuzz Engine

**Specification:** Given an integer $n$:

- Divisible by `3` and `5` $\rightarrow$ `"FizzBuzz"`
- Divisible by `3` $\rightarrow$ `"Fizz"`
- Divisible by `5` $\rightarrow$ `"Buzz"`
- Otherwise $\rightarrow$ String representation of $n$ (e.g., `"1"`, `"2"`, `"4"`)

### 2.1 Iterative Implementation (`FizzBuzz.java`)

Starting with simple failing tests for `3` (`testForDivisibleByThree`), `5` (`testForDivisibleByFive`), `15` (`testForDivisibleByThreeAndFive`), and `1` (`testForNotDivisibleByThreeOrFive`), we arrive at a clean refactored implementation using `StringBuilder`:

```java
package com.luv2code.junitdemo.tdd;

public class FizzBuzz {

    public static String compute(int i) {
        StringBuilder result = new StringBuilder();

        if (i % 3 == 0) {
            result.append("Fizz");
        }
        if (i % 5 == 0) {
            result.append("Buzz");
        }
        if (result.isEmpty()) {
            result.append(i);
        }

        return result.toString();
    }
}
```

Notice how refactoring to `StringBuilder` eliminates the duplicated `i % 3 == 0 && i % 5 == 0` conditional branch while keeping every unit test green.

---

## 3. Scaling Test Coverage with `@ParameterizedTest`

Writing separate `@Test` methods—or manually looping over a 2D `String[][]` array inside a single test—has a critical flaw: if an early iteration fails, the loop aborts and hides failures for subsequent inputs, and reporting lacks per-input granularity.

JUnit Jupiter's **`@ParameterizedTest`** executes the test method once **per input row**, reporting each invocation independently in IDE and Maven reports.

### 3.1 Parameterized Data Sources

| Source Annotation | Input Origin | Best Use Case |
| :--- | :--- | :--- |
| **`@ValueSource`** | Inline primitive/String array (`ints = {1, 2, 3}`) | Single-argument boundary tests. |
| **`@CsvSource`** | Inline CSV string rows (`{"1,1", "3,Fizz", "15,FizzBuzz"}`) | Multi-argument input/expected pairs in small matrices. |
| **`@CsvFileSource`** | External `.csv` file on classpath (`resources = "/large-test-data.csv"`) | Large regression matrices (100+ rows) maintained outside Java code. |
| **`@EnumSource`** | Java `enum` constants | Exhaustive verification across every enum value. |
| **`@MethodSource`** | Static factory method returning `Stream<Arguments>` | Complex domain objects or non-literal test fixtures. |

### 3.2 Inline CSV & External CSV File Tests (`FizzBuzzTest.java`)

```java
package com.luv2code.tdd;

import com.luv2code.junitdemo.tdd.FizzBuzz;
import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvFileSource;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.assertEquals;

@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class FizzBuzzTest {

    @DisplayName("Divisible by Three")
    @Test
    @Order(1)
    void testForDivisibleByThree() {
        assertEquals("Fizz", FizzBuzz.compute(3), "Should return Fizz");
    }

    @DisplayName("Divisible by Five")
    @Test
    @Order(2)
    void testForDivisibleByFive() {
        assertEquals("Buzz", FizzBuzz.compute(5), "Should return Buzz");
    }

    @DisplayName("Divisible by Three and Five")
    @Test
    @Order(3)
    void testForDivisibleByThreeAndFive() {
        assertEquals("FizzBuzz", FizzBuzz.compute(15), "Should return FizzBuzz");
    }

    @DisplayName("Not Divisible by Three or Five")
    @Test
    @Order(4)
    void testForNotDivisibleByThreeOrFive() {
        assertEquals("1", FizzBuzz.compute(1), "Should return 1");
    }

    @DisplayName("Testing with Small data file")
    @ParameterizedTest(name = "value={0}, expected={1}")
    @CsvFileSource(resources = "/small-test-data.csv")
    @Order(5)
    void testSmallDataFile(int value, String expected) {
        assertEquals(expected, FizzBuzz.compute(value));
    }

    @DisplayName("Testing with Medium data file")
    @ParameterizedTest(name = "value={0}, expected={1}")
    @CsvFileSource(resources = "/medium-test-data.csv")
    @Order(6)
    void testMediumDataFile(int value, String expected) {
        assertEquals(expected, FizzBuzz.compute(value));
    }

    @DisplayName("Testing with Large data file")
    @ParameterizedTest(name = "value={0}, expected={1}")
    @CsvFileSource(resources = "/large-test-data.csv")
    @Order(7)
    void testLargeDataFile(int value, String expected) {
        assertEquals(expected, FizzBuzz.compute(value));
    }
}
```

!!! note "Do Not Combine `@Test` and `@ParameterizedTest`"
    Never place `@Test` on a `@ParameterizedTest` method—doing so causes JUnit to attempt running the method twice (once as a zero-arg `@Test`, failing with `ParameterResolutionException`). Also note that `name = "value={0}, expected={1}"` formats each test case clearly in test reports.
