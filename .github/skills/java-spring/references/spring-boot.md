# Spring Boot Best Practices

## Application Structure

```
src/main/java/com/example/app/
├── Application.java           # @SpringBootApplication entry point
├── config/                    # @Configuration classes
├── controller/                # @RestController — thin, delegate to service
├── service/                   # Business logic, @Service, @Transactional
├── repository/                # Data access, @Repository (JPA/JDBC)
├── model/                     # JPA @Entity classes
├── dto/                       # Request/Response DTOs (no JPA annotations)
├── exception/                 # Custom exceptions + @ControllerAdvice
└── util/                      # Stateless utility classes
```

## Layer Responsibilities

| Layer | Annotation | Responsibility |
|-------|-----------|----------------|
| Controller | `@RestController` | HTTP mapping only; validate input; call service |
| Service | `@Service` | Business logic; orchestrate repositories; throw domain exceptions |
| Repository | `@Repository` | Data access only; never contain business logic |
| Entity | `@Entity` | JPA mapping; no business logic; use Lombok `@Data` cautiously |

## Key Annotations

```java
// Application entry
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// Configuration
@Configuration
@EnableWebMvc      // only when customizing MVC
public class WebConfig implements WebMvcConfigurer { }

// Properties binding
@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
    @NotBlank String name,
    @Min(1) int maxRetries
) { }
```

## Dependency Injection

- Prefer **constructor injection** over field injection (`@Autowired` on fields is discouraged)
- Use `final` fields; let Lombok `@RequiredArgsConstructor` generate the constructor

```java
@Service
@RequiredArgsConstructor
public class EmployeeService {
    private final EmployeeRepository employeeRepository;
    private final EmailService emailService;
}
```

## Transaction Management

- Place `@Transactional` on **service** methods, never controllers or repositories
- Use `@Transactional(readOnly = true)` for queries to improve performance
- Avoid `@Transactional` on `private` methods (Spring AOP proxy limitation)

## Profiles & Configuration

```yaml
# application.yml — base config
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASS}

# application-dev.yml — dev overrides
spring:
  datasource:
    url: jdbc:h2:mem:testdb
```

```java
@Profile("dev")
@Bean
public DataSource devDataSource() { ... }
```

## Actuator & Health Checks

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: when-authorized
```

## Anti-patterns to Avoid

- Do NOT inject `ApplicationContext` into business classes
- Do NOT use `@Autowired` on fields — use constructor injection
- Do NOT put `@Transactional` on controllers
- Do NOT return JPA entities directly from controllers — use DTOs
- Do NOT use `@SpringBootTest` for unit tests — it starts the full context
