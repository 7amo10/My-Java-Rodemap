---
id: phase-4-week-13-section-12-testing-spring-boot-rest-apis
aliases: []
tags:
- rest-api-testing
- mockmvc
- jsonpath
- hamcrest
- objectmapper
- transactional
- entity-manager
- rest-controller-advice
- phase-4
---

# Section 12: Testing Spring Boot REST APIs (`MockMvc`, `ObjectMapper` & `JsonPath`)

## 1. Shifting from HTML Views to JSON REST APIs

In this section, `GradebookController` transitions from a Thymeleaf `@Controller` into a **`@RestController`** returning `application/json` payloads and structured HTTP error responses (`StudentOrGradeErrorResponse` with HTTP `404 Not Found` / `400 Bad Request` via `@ExceptionHandler`).

Instead of `ModelAndViewAssert`, REST API tests verify three orthogonal contracts on every endpoint:

1. **HTTP Status Code:** `status().isOk()` (`200`), `status().is4xxClientError()` (`404` / `400`).
2. **Media Content-Type:** `content().contentType(MediaType.APPLICATION_JSON)`.
3. **JSON Payload Structure & Values:** Using **JsonPath** (`jsonPath("$.firstname", is("Eric"))`) and **Hamcrest Matchers** (`hasSize(2)`, `is(...)`), both included transitively in `spring-boot-starter-test`.

```mermaid
flowchart LR
    TEST["GradeBookControllerTest<br/>(@Transactional + @AutoConfigureMockMvc)"] -->|"ObjectMapper.writeValueAsString(student)"| MOCKMVC["MockMvc"]
    MOCKMVC -->|"HTTP GET / POST / DELETE"| REST["@RestController (GradebookController)"]
    REST -->|"Throws StudentOrGradeNotFoundException"| ADV["@ExceptionHandler -> 404 JSON"]
    REST -->|"Returns DTO / List JSON"| ASSERT["jsonPath('$.id', is(1))<br/>jsonPath('$', hasSize(2))"]
```

---

## 2. `@Transactional` Test Isolation & `EntityManager` Setup

Here, `GradeBookControllerTest` adds `@Transactional` at the class level alongside `@PersistenceContext private EntityManager entityManager;` and `@Autowired ObjectMapper objectMapper;`:

```java
@TestPropertySource("/application-test.properties")
@AutoConfigureMockMvc
@SpringBootTest
@Transactional
public class GradeBookControllerTest {

    @PersistenceContext
    private EntityManager entityManager;

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    ObjectMapper objectMapper;

    @Autowired
    private CollegeStudent student;

    public static final MediaType APPLICATION_JSON_UTF8 = MediaType.APPLICATION_JSON;
    ...
}
```

### 2.1 Harness Breakdown

- **`@Transactional` on the Test Class:** Wraps every `@Test` method in a transaction that automatically **rolls back** upon completion, preventing dirty entity state from leaking across tests.
- **`@PersistenceContext EntityManager` + `entityManager.flush()`:** Allows tests to insert JPA entities directly via `entityManager.persist(student)` and immediately flush SQL to H2 (`entityManager.flush()`) so subsequent `mockMvc.perform(...)` queries observe the new row within the same transaction.
- **`ObjectMapper`:** Spring Boot's auto-configured Jackson `ObjectMapper` serializes Java POJOs (`CollegeStudent`) into valid JSON request bodies (`objectMapper.writeValueAsString(student)`).

---

## 3. Detailed REST Endpoint Test Walkthroughs

### 3.1 `GET /` & `POST /` with `ObjectMapper` and `JsonPath`

```java
@Test
public void getStudentHttpRequest() throws Exception {
    student.setFirstname("Ramy");
    student.setLastname("Scott");
    student.setEmailAddress("ramy.scott@luv2code_school.com");
    entityManager.persist(student);
    entityManager.flush();

    mockMvc.perform(MockMvcRequestBuilders.get("/"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(APPLICATION_JSON_UTF8))
            .andExpect(jsonPath("$", hasSize(2)));
}

@Test
public void createStudentHttpRequest() throws Exception {
    student.setFirstname("Chad");
    student.setLastname("Darby");
    student.setEmailAddress("chad.darby@luv2code_school.com");

    mockMvc.perform(post("/")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(student)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$", hasSize(2)));

    CollegeStudent verifyStudent = studentDao.findByEmailAddress("chad.darby@luv2code_school.com");
    assertNotNull(verifyStudent, "Student should be valid");
}
```

#### Code Breakdown
- **`jsonPath("$", hasSize(2))`:** `$` selects the **root JSON array** returned by `GET /` and `POST /`, while Hamcrest's `hasSize(2)` asserts it contains 2 elements (`1` seeded in `@BeforeEach` + `1` persisted in the test).
- **`@RequestBody` JSON Serialization:** Unlike Section 8's `@ModelAttribute` form test, `POST /` on `@RestController` expects `@RequestBody CollegeStudent`, so `.contentType(MediaType.APPLICATION_JSON).content(objectMapper.writeValueAsString(student))` sends a raw JSON body.

### 3.2 `DELETE /student/{id}` & `GET /studentInformation/{id}` (Success & `404` Error Payloads)

```java
@Test
public void deleteStudentHttpRequest() throws Exception {
    assertTrue(studentDao.findById(1).isPresent());

    mockMvc.perform(MockMvcRequestBuilders.delete("/student/{id}", 1))
            .andExpect(status().isOk())
            .andExpect(content().contentType(APPLICATION_JSON_UTF8))
            .andExpect(jsonPath("$", hasSize(0)));

    assertFalse(studentDao.findById(1).isPresent());
}

@Test
public void deleteStudentHttpRequestErrorPage() throws Exception {
    assertFalse(studentDao.findById(0).isPresent());

    mockMvc.perform(MockMvcRequestBuilders.delete("/student/{id}", 0))
            .andExpect(status().is4xxClientError())
            .andExpect(jsonPath("$.status", is(404)))
            .andExpect(jsonPath("$.message", is("Student or Grade was not found")));
}

@Test
public void studentInformationHttpRequest() throws Exception {
    assertTrue(studentDao.findById(1).isPresent());

    mockMvc.perform(MockMvcRequestBuilders.get("/studentInformation/{id}", 1))
            .andExpect(status().isOk())
            .andExpect(content().contentType(APPLICATION_JSON_UTF8))
            .andExpect(jsonPath("$.id", is(1)))
            .andExpect(jsonPath("$.firstname", is("Eric")))
            .andExpect(jsonPath("$.lastname", is("Roby")))
            .andExpect(jsonPath("$.emailAddress", is("eric.roby@luv2code_school.com")));
}
```

#### Code Breakdown
- **True HTTP `DELETE` Verb:** REST endpoints use `MockMvcRequestBuilders.delete("/student/{id}", 1)` instead of `GET /delete/student/{id}`.
- **`@ExceptionHandler` 404 Verification:** Deleting or querying `id = 0` throws `StudentOrGradeNotFoundException`, intercepted by `@ExceptionHandler` to emit `404 Not Found` with JSON `{ "status": 404, "message": "Student or Grade was not found", "timeStamp": ... }`, verified via `status().is4xxClientError()` and `jsonPath("$.status", is(404))`.

### 3.3 Nested `JsonPath` Assertions on Grades (`POST /grades` & `DELETE /grades/{id}/{gradeType}`)

```java
@Test
public void createAValidGradeHttpRequest() throws Exception {
    this.mockMvc.perform(post("/grades")
                    .contentType(MediaType.APPLICATION_JSON)
                    .param("grade", "90.00")
                    .param("gradeType", "math")
                    .param("studentId", "1"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(APPLICATION_JSON_UTF8))
            .andExpect(jsonPath("$.id", is(1)))
            .andExpect(jsonPath("$.firstname", is("Eric")))
            .andExpect(jsonPath("$.studentGrades.mathGradeResults", hasSize(2)));
}

@Test
public void deleteAValidGradeHttpRequest() throws Exception {
    assertTrue(mathGradeDao.findById(1).isPresent());

    mockMvc.perform(MockMvcRequestBuilders.delete("/grades/{id}/{gradeType}", 1, "math"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(APPLICATION_JSON_UTF8))
            .andExpect(jsonPath("$.id", is(1)))
            .andExpect(jsonPath("$.studentGrades.mathGradeResults", hasSize(0)));
}
```

#### Code Breakdown
- **Nested Path Traversal (`$.studentGrades.mathGradeResults`):** Navigates from the root `GradebookCollegeStudent` JSON object (`$`) into its nested `studentGrades` object and asserts the exact array size of `mathGradeResults` (`2` after creation, `0` after deletion).
- **Negative Grade Cases:** Both `studentId = "0"` and `gradeType = "literature"` on `POST /grades` or `DELETE /grades/{id}/{gradeType}` return `404` with `jsonPath("$.status", is(404))`.

---

## 4. `JsonPath` Expression Quick Reference

| `JsonPath` Expression | Target Element | Example Assertion |
| :--- | :--- | :--- |
| `$` | Root JSON array or object | `jsonPath("$", hasSize(2))` |
| `$.id`, `$.firstname` | Top-level scalar property | `jsonPath("$.firstname", is("Eric"))` |
| `$.studentGrades.mathGradeResults` | Nested JSON array property | `jsonPath("$.studentGrades.mathGradeResults", hasSize(2))` |
| `$[0].emailAddress` | Property on first element of root array | `jsonPath("$[0].emailAddress", is("eric.roby@luv2code_school.com"))` |
| `$.status`, `$.message` | Error response DTO fields | `jsonPath("$.status", is(404))` |
