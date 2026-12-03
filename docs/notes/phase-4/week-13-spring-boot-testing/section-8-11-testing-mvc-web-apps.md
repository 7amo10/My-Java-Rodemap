---
id: phase-4-week-13-section-8-11-testing-mvc-web-apps
aliases: []
tags:
- mockmvc
- spring-mvc
- thymeleaf
- model-and-view-assert
- mock-http-servlet-request
- auto-configure-mockmvc
- sql-scripts
- tdd
- phase-4
---

# Sections 8–11: Testing Spring Boot MVC Web Apps (`MockMvc`, Thymeleaf, Multi-Subject Grades & SQL Fixtures)

## 1. Testing Spring MVC Controllers Without an Embedded Server

Testing `@Controller` endpoints by booting Tomcat and clicking through Thymeleaf forms manually is slow and non-reproducible. Spring Test solves this with **`MockMvc`**—an in-memory Spring MVC test harness that dispatches simulated HTTP requests through the full `DispatcherServlet` pipeline (handler mapping, `@ModelAttribute` / `@RequestParam` / `@PathVariable` binding, controller execution, and `ModelAndView` resolution) without opening a network socket.

```mermaid
flowchart LR
    TEST["GradeBookControllerTest<br/>(@AutoConfigureMockMvc + @SpringBootTest)"] -->|"mockMvc.perform(get / post)"| MOCKMVC["MockMvc<br/>(In-Memory DispatcherServlet)"]
    MOCKMVC -->|"Routes &amp; Binds Params"| CTRL["GradebookController (@Controller)"]
    CTRL -->|"Business Logic"| SVC["StudentAndGradeService (@Transactional)"]
    SVC -->|"JPA Repositories"| H2["Embedded H2 Database<br/>(Seeded via JdbcTemplate + @Value SQL)"]
    CTRL -->|"Returns View Name + Model"| MAV["MvcResult -> ModelAndView<br/>ModelAndViewAssert.assertViewName(...)"]
```

### 1.1 The Five-Step `MockMvc` Testing Workflow

1. **Autoconfigure:** Annotate the test class with `@AutoConfigureMockMvc`, `@SpringBootTest`, and `@TestPropertySource("/application-test.properties")`.
2. **Inject `MockMvc`:** Wire `@Autowired private MockMvc mockMvc;` (plus DAOs and services to verify database side effects).
3. **Perform Simulated HTTP Requests:** Call `mockMvc.perform(MockMvcRequestBuilders.get(...))` or `post(...).param(...)`.
4. **Define HTTP Expectations:** Chain `.andExpect(status().isOk()).andReturn()` to capture `MvcResult`.
5. **Assert `ModelAndView` & Database State:** Extract `ModelAndView mav = mvcResult.getModelAndView();`, assert view names with `ModelAndViewAssert.assertViewName(mav, ...)`, and verify persistence via DAOs.

---

## 2. Test Class Harness & Externalized SQL Fixtures (Section 10)

When both `StudentAndGradeServiceTest` and `GradeBookControllerTest` require identical H2 seed data (`student`, `math_grade`, `science_grade`, `history_grade`), duplicating raw SQL inside Java strings creates maintenance drift. Externalize all 8 SQL scripts into `application-test.properties` and inject them via `@Value`:

```java
@TestPropertySource("/application-test.properties")
@AutoConfigureMockMvc
@SpringBootTest
public class GradeBookControllerTest {

    private static MockHttpServletRequest request;

    @Autowired private JdbcTemplate jdbc;
    @Autowired private MockMvc mockMvc;
    @Autowired private StudentDao studentDao;
    @Autowired private StudentAndGradeService studentService;
    @Autowired private MathGradesDao mathGradesDao;

    @Value("${sql.script.create.student}") private String sqlAddStudent;
    @Value("${sql.script.create.math.grade}") private String sqlAddMathGrade;
    @Value("${sql.script.create.science.grade}") private String sqlAddScienceGrade;
    @Value("${sql.script.create.history.grade}") private String sqlAddHistoryGrade;

    @Value("${sql.script.delete.student}") private String sqlDeleteStudent;
    @Value("${sql.script.delete.math.grade}") private String sqlDeleteMathGrade;
    @Value("${sql.script.delete.science.grade}") private String sqlDeleteScienceGrade;
    @Value("${sql.script.delete.history.grade}") private String sqlDeleteHistoryGrade;

    @BeforeAll
    public static void setup() {
        request = new MockHttpServletRequest();
        request.setParameter("firstname", "John");
        request.setParameter("lastname", "Doe");
        request.setParameter("emailAddress", "chad.darby@luv2code_school.com");
    }

    @BeforeEach
    public void beforeEach() {
        jdbc.execute(sqlAddStudent);
        jdbc.execute(sqlAddMathGrade);
        jdbc.execute(sqlAddScienceGrade);
        jdbc.execute(sqlAddHistoryGrade);
    }

    @AfterEach
    public void setupAfterTransaction() {
        jdbc.execute(sqlDeleteStudent);
        jdbc.execute(sqlDeleteMathGrade);
        jdbc.execute(sqlDeleteScienceGrade);
        jdbc.execute(sqlDeleteHistoryGrade);
    }
}
```

### 2.1 Harness Breakdown: Why Each Piece Exists
- **`@TestPropertySource("/application-test.properties")`:** Points Spring Boot to the H2 test configuration and SQL script properties instead of production MySQL settings.
- **`@AutoConfigureMockMvc`:** Instructs Spring Boot Test to build and register the `MockMvc` bean wired to the full `ApplicationContext` without launching Tomcat.
- **`@BeforeAll static void setup()` with `MockHttpServletRequest`:** Builds a reusable mock servlet request once per test class holding standard form parameters (`firstname`, `lastname`, `emailAddress`) so individual `POST` tests stay concise.
- **`@BeforeEach` / `@AfterEach` with `JdbcTemplate`:** Seeds `student` (`id=1`) and one grade per subject (`id=1`) before every test, then deletes all rows and resets H2 auto-increment counters (`ALTER TABLE ... RESTART WITH 1`) after every test so tests remain strictly isolated.

---

## 3. Controller Architecture Under Test (`GradebookController.java`)

```java
@Controller
public class GradebookController {

    @Autowired
    private StudentAndGradeService studentService;

    @RequestMapping(value = "/", method = RequestMethod.GET)
    public String getStudents(Model m) {
        Iterable<CollegeStudent> collegeStudents = studentService.getGradebook();
        m.addAttribute("students", collegeStudents);
        return "index";
    }

    @PostMapping(value = "/")
    public String createStudent(@ModelAttribute("student") CollegeStudent student, Model m) {
        studentService.createStudent(student.getFirstname(), student.getLastname(), student.getEmailAddress());
        Iterable<CollegeStudent> collegeStudents = studentService.getGradebook();
        m.addAttribute("students", collegeStudents);
        return "index";
    }

    @GetMapping("/delete/student/{id}")
    public String deleteStudent(@PathVariable int id, Model m) {
        if (!studentService.checkIfStudentIsNull(id)) {
            return "error";
        }
        studentService.deleteStudent(id);
        m.addAttribute("students", studentService.getGradebook());
        return "index";
    }

    @GetMapping("/studentInformation/{id}")
    public String studentInformation(@PathVariable int id, Model m) {
        if (!studentService.checkIfStudentIsNull(id)) {
            return "error";
        }
        studentService.configureStudentInformationModel(id, m);
        return "studentInformation";
    }

    @PostMapping(value = "/grades")
    public String createGrade(@RequestParam("grade") double grade,
                              @RequestParam("gradeType") String gradeType,
                              @RequestParam("studentId") int studentId,
                              Model m) {
        if (!studentService.checkIfStudentIsNull(studentId)) {
            return "error";
        }
        boolean success = studentService.createGrade(grade, studentId, gradeType);
        if (!success) {
            return "error";
        }
        studentService.configureStudentInformationModel(studentId, m);
        return "studentInformation";
    }

    @GetMapping("/grades/{id}/{gradeType}")
    public String deleteGrade(@PathVariable int id, @PathVariable String gradeType, Model m) {
        int studentId = studentService.deleteGrade(id, gradeType);
        if (studentId == 0) {
            return "error";
        }
        studentService.configureStudentInformationModel(studentId, m);
        return "studentInformation";
    }
}
```

### 3.1 Controller Design Breakdown
- **Model Hydration (`m.addAttribute("students", ...)`):** Both `getStudents()` and `createStudent()` populate the `"students"` attribute before returning `"index"` so Thymeleaf renders the updated table immediately.
- **Guard-Clause Error Routing:** Every ID-based handler (`deleteStudent`, `studentInformation`, `createGrade`) checks `studentService.checkIfStudentIsNull(id)` first and returns `"error"` early if the student does not exist—avoiding `NoSuchElementException` or `500` errors.
- **Centralized Model Assembly (`configureStudentInformationModel(id, m)`):** `studentInformation`, `createGrade`, and `deleteGrade` all delegate to `studentService.configureStudentInformationModel(id, m)` to populate `"student"`, `"mathAverage"`, `"scienceAverage"`, and `"HistoryAverage"` consistently before rendering `"studentInformation"`.
- **Returning Parent ID from `deleteGrade()`:** Because `/grades/{id}/{gradeType}` only receives the grade's primary key (`id`), `studentService.deleteGrade()` looks up the grade's `studentId` before deleting it and returns that `studentId` (or `0` if missing) so the controller knows which student's `"studentInformation"` page to reload.

!!! warning "Subtle Copy-Paste Bug to Watch in `configureStudentInformationModel()`"
    In `StudentAndGradeService.configureStudentInformationModel()`, check each subject's own list (`getScienceGradeResults().isEmpty()`, `getHistoryGradeResults().isEmpty()`) rather than reusing `getMathGradeResults().isEmpty()`. Otherwise, a student with Science or History grades but zero Math grades would display `"N/A"` for all subjects!

---

## 4. Detailed `MockMvc` Test Walkthroughs

### 4.1 Student Listing (`GET /`) & Form Creation (`POST /`)

```java
@Test
public void getStudentHttpRequest() throws Exception {
    MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.get("/"))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "index");
}

@Test
public void createStudentHttpRequest() throws Exception {
    MvcResult mvcResult = this.mockMvc.perform(post("/")
                    .contentType(MediaType.APPLICATION_JSON)
                    .param("firstname", Objects.requireNonNull(request.getParameterValues("firstname")))
                    .param("lastname", Objects.requireNonNull(request.getParameterValues("lastname")))
                    .param("emailAddress", Objects.requireNonNull(request.getParameterValues("emailAddress"))))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "index");

    CollegeStudent verifyStudent = studentDao.findByEmailAddress("chad.darby@luv2code_school.com");
    assertNotNull(verifyStudent, "Student should be found");
}
```

#### Code Breakdown
1. **Why `.param(...)` Drives `@ModelAttribute`:** Even though `.contentType(MediaType.APPLICATION_JSON)` is present in the test, `GradebookController.createStudent()` uses `@ModelAttribute("student") CollegeStudent`—which Spring MVC binds from HTTP request **parameters** (`.param("firstname", ...)`), not a JSON request body.
2. **Dual Verification (View + Database):** Asserting `ModelAndViewAssert.assertViewName(mav, "index")` only proves the controller returned `"index"`. Querying `studentDao.findByEmailAddress(...)` afterward proves the `POST` actually persisted the new `CollegeStudent` row into H2.

### 4.2 Student Deletion (`GET /delete/student/{id}`) — Valid & Error Paths

```java
@Test
public void deleteStudentHttpRequest() throws Exception {
    assertTrue(studentDao.findById(1).isPresent());

    MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.get("/delete/student/{id}", 1))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "index");
    assertFalse(studentDao.findById(1).isPresent());
}

@Test
public void deleteStudentHttpRequestErrorPage() throws Exception {
    MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.get("/delete/student/{id}", 0))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "error");
}
```

#### Code Breakdown
- **Precondition Assertion (`assertTrue(studentDao.findById(1).isPresent())`):** Proves student `1` actually exists before the request runs, ensuring the test cannot pass trivially on an empty table.
- **URI Template Variables (`.get("/delete/student/{id}", 1)`):** `MockMvcRequestBuilders` substitutes `{id}` cleanly with `1`, binding `@PathVariable int id`.
- **Negative Path (`id = 0`):** Triggers `!studentService.checkIfStudentIsNull(0)` in the controller, returning `"error"` with HTTP `200 OK` (Thymeleaf error view).

### 4.3 Student Information & Grade Creation (`POST /grades`)

```java
@Test
public void studentInformationHttpRequest() throws Exception {
    assertTrue(studentDao.findById(1).isPresent());

    MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.get("/studentInformation/{id}", 1))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "studentInformation");
}

@Test
public void createValidGradeHttpRequest() throws Exception {
    assertTrue(studentDao.findById(1).isPresent());
    GradebookCollegeStudent student = studentService.studentInformation(1);
    assertEquals(1, student.getStudentGrades().getMathGradeResults().size());

    MvcResult mvcResult = this.mockMvc.perform(post("/grades")
                    .param("grade", "85.00")
                    .param("gradeType", "math")
                    .param("studentId", "1"))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndView mav = mvcResult.getModelAndView();
    assertNotNull(mav);
    ModelAndViewAssert.assertViewName(mav, "studentInformation");

    student = studentService.studentInformation(1);
    assertEquals(2, student.getStudentGrades().getMathGradeResults().size());
}
```

#### Code Breakdown
- **Before/After Collection Size Check:** Before `POST /grades`, `studentInformation(1)` has `1` math grade (seeded by `@BeforeEach`). After submitting `grade=85.00`, `gradeType=math`, `studentId=1`, `mathGradeResults.size()` increments to `2` and the view resolves to `"studentInformation"`.
- **Boundary & Validation Rejection Tests:**
  - Sending `studentId = "0"` hits the controller's `checkIfStudentIsNull(0)` guard and returns `"error"`.
  - Sending `gradeType = "literature"` passes the student check, fails `studentService.createGrade(...)` (which only accepts `"math"`, `"science"`, `"history"`), and returns `false` $\rightarrow$ `"error"`.

### 4.4 Grade Deletion (`GET /grades/{id}/{gradeType}`)

```java
@Test
public void deleteValidGradeHttpRequest() throws Exception {
    assertTrue(mathGradesDao.findById(1).isPresent());

    MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.get("/grades/{id}/{gradeType}", 1, "math"))
            .andExpect(status().isOk())
            .andReturn();

    ModelAndViewAssert.assertViewName(mvcResult.getModelAndView(), "studentInformation");
    assertFalse(mathGradesDao.findById(1).isPresent());
}
```

#### Code Breakdown
- **Multi-Variable Path Substitution:** `.get("/grades/{id}/{gradeType}", 1, "math")` binds `id = 1` and `gradeType = "math"` positionally.
- **Error Branch Coverage:** Both non-existent grade IDs (`id = 2`, returning `studentId = 0`) and unsupported subjects (`gradeType = "literature"`, returning `studentId = 0`) trigger `if (studentId == 0) return "error";`, verified via `ModelAndViewAssert.assertViewName(..., "error")`.

---

## 5. End-to-End MVC Endpoint & Assertion Matrix

| HTTP Route | Controller Binding | Valid Path View | Invalid / Error Path View | Database Side Effect Verified |
| :--- | :--- | :--- | :--- | :--- |
| `GET /` | `Model m` | `"index"` | — | Reads all `CollegeStudent` rows into `"students"`. |
| `POST /` | `@ModelAttribute("student")` | `"index"` | — | Persists new student; verified via `findByEmailAddress()`. |
| `GET /delete/student/{id}` | `@PathVariable int id` | `"index"` | `"error"` (`id=0`) | Deletes student + cascade-deletes all subject grades. |
| `GET /studentInformation/{id}` | `@PathVariable int id` | `"studentInformation"` | `"error"` (`id=0`) | Populates `student`, `mathAverage`, `scienceAverage`, `HistoryAverage`. |
| `POST /grades` | `@RequestParam` (`grade`, `gradeType`, `studentId`) | `"studentInformation"` | `"error"` (`studentId=0` or `"literature"`) | Persists `MathGrade` / `ScienceGrade` / `HistoryGrade`. |
| `GET /grades/{id}/{gradeType}` | `@PathVariable` (`id`, `gradeType`) | `"studentInformation"` | `"error"` (`id=2` or `"literature"`) | Removes grade row; verified via `findById(1).isEmpty()`. |
