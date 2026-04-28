# Unit & Integration Testing

## Dependencies (Gradle)

```groovy
dependencies {
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    // spring-boot-starter-test includes:
    //   JUnit 5 (jupiter), Mockito, AssertJ, Hamcrest, MockMvc, JSONAssert
}
```

## Unit Testing — Service Layer

Use **Mockito** to isolate the class under test. Do NOT start a Spring context.

```java
@ExtendWith(MockitoExtension.class)
class EmployeeServiceTest {

    @Mock
    private EmployeeRepository employeeRepository;

    @InjectMocks
    private EmployeeServiceImpl employeeService;

    @Test
    void findById_returnsEmployee_whenFound() {
        // Arrange
        var entity = new Employee(1L, "Alice", "Smith", "alice@example.com");
        when(employeeRepository.findById(1L)).thenReturn(Optional.of(entity));

        // Act
        var result = employeeService.findById(1L);

        // Assert
        assertThat(result.firstName()).isEqualTo("Alice");
        verify(employeeRepository).findById(1L);
    }

    @Test
    void findById_throwsNotFoundException_whenMissing() {
        when(employeeRepository.findById(99L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> employeeService.findById(99L))
            .isInstanceOf(EmployeeNotFoundException.class)
            .hasMessageContaining("99");
    }
}
```

## Unit Testing — Controller Layer (MockMvc)

Use `@WebMvcTest` — loads only the web layer, mocks services.

```java
@WebMvcTest(EmployeeController.class)
class EmployeeControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private EmployeeService employeeService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void getEmployee_returns200_withBody() throws Exception {
        var response = new EmployeeResponse(1L, "Alice", "Smith", "alice@example.com",
                                            new BigDecimal("75000"), LocalDateTime.now());
        when(employeeService.findById(1L)).thenReturn(response);

        mockMvc.perform(get("/api/employees/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.firstName").value("Alice"))
               .andExpect(jsonPath("$.email").value("alice@example.com"));
    }

    @Test
    void createEmployee_returns201_withLocation() throws Exception {
        var request = new EmployeeRequest("Alice", "Smith", "alice@example.com",
                                          new BigDecimal("75000"));
        var response = new EmployeeResponse(1L, "Alice", "Smith", "alice@example.com",
                                            new BigDecimal("75000"), LocalDateTime.now());
        when(employeeService.create(any())).thenReturn(response);

        mockMvc.perform(post("/api/employees")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content(objectMapper.writeValueAsString(request)))
               .andExpect(status().isCreated())
               .andExpect(header().exists("Location"));
    }
}
```

## Integration Testing — Full Context

Use `@SpringBootTest` + `@AutoConfigureMockMvc` for end-to-end slice tests.

```java
@SpringBootTest
@AutoConfigureMockMvc
@Transactional   // rolls back after each test
class EmployeeIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private EmployeeRepository employeeRepository;

    @Test
    void createAndRetrieveEmployee_roundTrip() throws Exception {
        // POST to create
        var createRequest = """
            {"firstName":"Bob","lastName":"Jones","email":"bob@test.com","salary":80000}
            """;

        var location = mockMvc.perform(post("/api/employees")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content(createRequest))
               .andExpect(status().isCreated())
               .andReturn()
               .getResponse()
               .getHeader("Location");

        // GET to verify
        mockMvc.perform(get(location))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.email").value("bob@test.com"));
    }
}
```

## Repository Testing

Use `@DataJpaTest` — loads only JPA context, auto-configures H2.

```java
@DataJpaTest
class EmployeeRepositoryTest {

    @Autowired
    private EmployeeRepository employeeRepository;

    @Test
    void findByEmail_returnsEmployee_whenExists() {
        var employee = new Employee(null, "Carol", "White", "carol@example.com");
        employeeRepository.save(employee);

        var found = employeeRepository.findByEmail("carol@example.com");
        assertThat(found).isPresent();
        assertThat(found.get().getFirstName()).isEqualTo("Carol");
    }
}
```

## Naming & Structure Rules

- Test method format: `methodName_expectedBehavior_whenCondition`
- Use **AAA pattern**: Arrange / Act / Assert with blank lines between sections
- One logical assertion concept per test (multiple `assertThat` is fine when related)
- Use `@DisplayName` for readability when method names are not self-explanatory
- Prefer `assertThat` (AssertJ) over JUnit's `assertEquals` — better failure messages
- Use `@ParameterizedTest` for boundary/edge cases

## Coverage Targets

| Layer | Minimum Coverage |
|-------|-----------------|
| Service | 90% |
| Controller | 80% |
| Repository | 70% (covered via integration) |
| Utility | 95% |
