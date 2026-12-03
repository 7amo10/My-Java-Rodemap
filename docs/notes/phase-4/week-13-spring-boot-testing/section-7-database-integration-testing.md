---
id: phase-4-week-13-section-7-database-integration-testing
aliases: []
tags:
- integration-testing
- h2
- jdbctemplate
- test-property-source
- sql-annotation
- sql-group
- transactional
- spring-data-jpa
- phase-4
---

# Section 7: Database Integration Testing with Embedded H2, `JdbcTemplate` & `@Sql`

## 1. Unit Testing vs. Database Integration Testing

Mocking DAOs with `@MockitoBean` proves that a service orchestrates calls correctly, but it **never verifies the persistence layer**. Mocks cannot catch:

- Broken `@Entity`, `@Table`, or `@Column` mappings.
- Invalid Spring Data JPA derived query method names (e.g., `findGradeByStudentId` vs. `findByEmailAddress`).
- Foreign key constraints, cascade deletions, or `0`-row updates.

**Database Integration Testing** executes real Spring Data JPA repositories and `@Service @Transactional` methods against an **in-memory embedded H2 database**:

- **Sub-Second Startup:** Runs inside the same JVM without external Docker/MySQL setup.
- **Zero Network Latency:** Executes SQL statements in memory.
- **Automatic Schema Lifecycle:** `spring.jpa.hibernate.ddl-auto=create-drop` generates tables from `@Entity` classes on startup and drops them on shutdown.

```mermaid
flowchart LR
    TEST["StudentAndGradeServiceTest<br/>(@TestPropertySource + @SpringBootTest)"] -->|"JdbcTemplate setup/cleanup"| H2["Embedded H2 DB<br/>(jdbc:h2:mem:testdb)"]
    TEST -->|"Calls Service"| SVC["StudentAndGradeService (@Transactional)"]
    SVC --> D1["StudentDao"]
    SVC --> D2["MathGradesDao"]
    SVC --> D3["ScienceGradesDao"]
    SVC --> D4["HistoryGradesDao"]
    D1 --> H2
    D2 --> H2
    D3 --> H2
    D4 --> H2
```

---

## 2. Deterministic Database State: `@TestPropertySource`, `JdbcTemplate` & Primary Key Reset

Every database integration test must start from a **known, deterministic state** and leave the database clean afterward.

```mermaid
sequenceDiagram
    autonumber
    participant Test as StudentAndGradeServiceTest
    participant H2 as Embedded H2 Database

    Test->>H2: @BeforeEach -> Insert Student (id=1) + Math/Science/History Grades (id=1)
    Note over Test, H2: Optional @Sql("/insertData.sql") runs AFTER @BeforeEach
    Test->>H2: @Test -> Execute Service & Assert Repository State
    Test->>H2: @AfterEach -> DELETE FROM all 4 tables + ALTER TABLE ... RESTART WITH 1

```

### 2.1 Externalizing Test Data & Cleanup SQL (`application-test.properties`)

Rather than duplicating raw SQL strings across multiple test classes, externalize both H2 connection settings and SQL setup/teardown scripts in `src/main/resources/application-test.properties`:

```properties
## H2 Test Database Credentials
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true

## SQL Setup & Teardown Scripts
sql.script.create.student=insert into student(firstname,lastname,email_address) \
  values ('Eric', 'Roby', 'eric.roby@luv2code_school.com')
sql.script.create.math.grade=insert into math_grade(student_id,grade) values (1,100.00)
sql.script.create.science.grade=insert into science_grade(student_id,grade) values (1,100.00)
sql.script.create.history.grade=insert into history_grade(student_id,grade) values (1,100.00)

sql.script.delete.student=DELETE FROM student; ALTER TABLE student ALTER COLUMN ID RESTART WITH 1
sql.script.delete.math.grade=DELETE FROM math_grade; ALTER TABLE math_grade ALTER COLUMN ID RESTART WITH 1
sql.script.delete.science.grade=DELETE FROM science_grade; ALTER TABLE science_grade ALTER COLUMN ID RESTART WITH 1
sql.script.delete.history.grade=DELETE FROM history_grade; ALTER TABLE history_grade ALTER COLUMN ID RESTART WITH 1
```

!!! warning "Why `ALTER TABLE ... ALTER COLUMN ID RESTART WITH 1` Is Mandatory"
    In H2 (and MySQL/PostgreSQL), `DELETE FROM student` removes rows **without resetting the auto-increment ID sequence**. If Test 1 inserts a student (`id = 1`) and deletes it without resetting the sequence, Test 2's `@BeforeEach` student receives `id = 2`—causing `checkIfStudentIsNull(1)`, `deleteStudent(1)`, and `studentInformation(1)` to fail unpredictably!

---

## 3. Complete Service & Repository Integration Suite (`StudentAndGradeServiceTest.java`)

```java
@TestPropertySource("/application-test.properties")
@SpringBootTest
public class StudentAndGradeServiceTest {

    @Autowired private JdbcTemplate jdbc;
    @Autowired private StudentAndGradeService studentService;
    @Autowired private StudentDao studentDao;
    @Autowired private MathGradesDao mathGradesDao;
    @Autowired private ScienceGradesDao scienceGradesDao;
    @Autowired private HistoryGradesDao historyGradesDao;

    @Value("${sql.script.create.student}") private String sqlAddStudent;
    @Value("${sql.script.create.math.grade}") private String sqlAddMathGrade;
    @Value("${sql.script.create.science.grade}") private String sqlAddScienceGrade;
    @Value("${sql.script.create.history.grade}") private String sqlAddHistoryGrade;

    @Value("${sql.script.delete.student}") private String sqlDeleteStudent;
    @Value("${sql.script.delete.math.grade}") private String sqlDeleteMathGrade;
    @Value("${sql.script.delete.science.grade}") private String sqlDeleteScienceGrade;
    @Value("${sql.script.delete.history.grade}") private String sqlDeleteHistoryGrade;

    @BeforeEach
    public void setupDatabase() {
        jdbc.execute(sqlAddStudent);
        jdbc.execute(sqlAddMathGrade);
        jdbc.execute(sqlAddScienceGrade);
        jdbc.execute(sqlAddHistoryGrade);
    }

    @Test
    public void createStudentService() {
        studentService.createStudent("Ahmed", "Ashour", "ahmed.ashour@luv2code_school.com");
        CollegeStudent student = studentDao.findByEmailAddress("ahmed.ashour@luv2code_school.com");
        assertEquals("ahmed.ashour@luv2code_school.com", student.getEmailAddress());
    }

    @Test
    public void deleteStudentService() {
        assertTrue(studentDao.findById(1).isPresent());
        assertTrue(mathGradesDao.findById(1).isPresent());
        assertTrue(scienceGradesDao.findById(1).isPresent());
        assertTrue(historyGradesDao.findById(1).isPresent());

        // Cascade delete removes student and all 3 subject grades
        studentService.deleteStudent(1);

        assertFalse(studentDao.findById(1).isPresent());
        assertFalse(mathGradesDao.findById(1).isPresent());
        assertFalse(scienceGradesDao.findById(1).isPresent());
        assertFalse(historyGradesDao.findById(1).isPresent());
    }

    @Test
    public void createGradeService() {
        assertTrue(studentService.createGrade(80.50, 1, "math"));
        assertTrue(studentService.createGrade(80.50, 1, "science"));
        assertTrue(studentService.createGrade(80.50, 1, "history"));

        assertEquals(2, ((Collection<MathGrade>) mathGradesDao.findGradeByStudentId(1)).size());
        assertEquals(2, ((Collection<ScienceGrade>) scienceGradesDao.findGradeByStudentId(1)).size());
        assertEquals(2, ((Collection<HistoryGrade>) historyGradesDao.findGradeByStudentId(1)).size());
    }

    @Test
    public void createGradeServiceReturnFalse() {
        assertFalse(studentService.createGrade(105.50, 1, "math"));   // Out of upper bound (> 100)
        assertFalse(studentService.createGrade(-5, 1, "math"));       // Out of lower bound (< 0)
        assertFalse(studentService.createGrade(80.50, 2, "math"));    // Non-existent studentId
        assertFalse(studentService.createGrade(80.50, 1, "literature")); // Unsupported subject
    }

    @Test
    public void studentInformation() {
        GradebookCollegeStudent info = studentService.studentInformation(1);
        assertNotNull(info);
        assertEquals("Eric", info.getFirstname());
        assertEquals(1, info.getStudentGrades().getMathGradeResults().size());
        assertEquals(1, info.getStudentGrades().getScienceGradeResults().size());
        assertEquals(1, info.getStudentGrades().getHistoryGradeResults().size());
    }

    @Sql("/insertData.sql")
    @Test
    public void getGradebookService() {
        List<CollegeStudent> students = new ArrayList<>();
        studentService.getGradebook().forEach(students::add);
        assertEquals(6, students.size()); // 1 from @BeforeEach + 5 from insertData.sql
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

---

## 4. Declarative SQL Fixtures & Cleanup Strategies

### 4.1 `@Sql`, `@SqlGroup` & `@SqlConfig`

- **`@Sql("/insertData.sql")`:** Executes a classpath `.sql` file immediately before the `@Test` method (after `@BeforeEach` finishes).
- **`@SqlGroup`:** Chains multiple `@Sql` scripts deterministically (e.g., `executionPhase = BEFORE_TEST_METHOD` for seeding and `AFTER_TEST_METHOD` for cleanup).
- **`@SqlConfig`:** Customizes SQL delimiters (`separator = ";"`) and comment prefixes (`commentPrefix = "--"`).

### 4.2 `JdbcTemplate` Cleanup (`@AfterEach`) vs. `@Transactional` Rollback

| Cleanup Strategy | Mechanics | Tradeoff |
| :--- | :--- | :--- |
| **`JdbcTemplate` in `@AfterEach`** | Explicitly executes `DELETE` + `RESTART WITH 1` after each test. | Tests run in real committed transactions, catching lazy-loading or commit-time constraint errors; slightly more boilerplate. |
| **`@Transactional` on Test Class** | Spring TestContext wraps each test in a transaction and automatically rolls it back at the end. | Zero cleanup SQL needed; **caveat:** Hibernate may defer SQL `INSERT`/`DELETE` until flush unless `entityManager.flush()` is called explicitly. |
