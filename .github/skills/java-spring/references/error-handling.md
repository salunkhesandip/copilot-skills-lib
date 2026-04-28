# Exception Handling & Logging

## Custom Exception Hierarchy

```java
// Base exception — always use RuntimeException for Spring transaction rollback
public class ApplicationException extends RuntimeException {
    private final String errorCode;

    public ApplicationException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public ApplicationException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() { return errorCode; }
}

// Domain-specific exceptions
public class EmployeeNotFoundException extends ApplicationException {
    public EmployeeNotFoundException(Long id) {
        super("EMPLOYEE_NOT_FOUND", "Employee not found with id: " + id);
    }
}

public class DuplicateEmailException extends ApplicationException {
    public DuplicateEmailException(String email) {
        super("DUPLICATE_EMAIL", "Employee already exists with email: " + email);
    }
}
```

## Global Exception Handler

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // Standard error response record
    public record ErrorResponse(
        String errorCode,
        String message,
        Instant timestamp,
        Map<String, String> fieldErrors
    ) { }

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(EmployeeNotFoundException ex) {
        log.warn("Resource not found: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(ex.getErrorCode(), ex.getMessage(),
                                    Instant.now(), null));
    }

    @ExceptionHandler(DuplicateEmailException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(DuplicateEmailException ex) {
        log.warn("Conflict: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(new ErrorResponse(ex.getErrorCode(), ex.getMessage(),
                                    Instant.now(), null));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        var fieldErrors = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                fe -> Objects.requireNonNullElse(fe.getDefaultMessage(), "Invalid value")
            ));
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(new ErrorResponse("VALIDATION_FAILED", "Request validation failed",
                                    Instant.now(), fieldErrors));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex, HttpServletRequest request) {
        log.error("Unhandled exception on {} {}", request.getMethod(), request.getRequestURI(), ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred",
                                    Instant.now(), null));
    }
}
```

## Logging with SLF4J + Logback

### Setup

```java
// Use Lombok @Slf4j — auto-generates:
//   private static final Logger log = LoggerFactory.getLogger(ClassName.class);

@Service
@Slf4j
@RequiredArgsConstructor
public class EmployeeServiceImpl implements EmployeeService {
    ...
}
```

### Log Level Guidelines

| Level | When to Use |
|-------|-------------|
| `ERROR` | Unexpected failures that need investigation |
| `WARN` | Expected failures, recoverable conditions (not-found, conflicts) |
| `INFO` | Business-significant events (created, deleted, payment processed) |
| `DEBUG` | Internal state useful for troubleshooting (not in production) |
| `TRACE` | Fine-grained tracing (method entry/exit) |

### Logging Patterns

```java
// DO: use parameterized messages (avoids string concat when level disabled)
log.info("Employee created with id={} email={}", employee.getId(), employee.getEmail());
log.warn("Login attempt failed for user={}", username);
log.error("Failed to send notification to employee={}", id, exception);

// DON'T: use string concatenation
log.info("Employee created with id=" + id);   // Bad

// DON'T: log sensitive data
log.info("Password reset for user={} password={}", username, password);  // Security risk
```

### Logback Configuration

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
    <springProfile name="default,dev">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="CONSOLE" />
        </root>
        <logger name="com.example" level="DEBUG" />
    </springProfile>

    <springProfile name="prod">
        <appender name="JSON_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder" />
        </appender>
        <root level="WARN">
            <appender-ref ref="JSON_CONSOLE" />
        </root>
    </springProfile>
</configuration>
```

## Structured Logging with MDC

Add trace/correlation IDs for distributed tracing:

```java
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        var traceId = Optional.ofNullable(request.getHeader("X-Trace-Id"))
                              .orElse(UUID.randomUUID().toString());
        MDC.put("traceId", traceId);
        response.setHeader("X-Trace-Id", traceId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

## Anti-patterns

- Do NOT catch and swallow exceptions: `catch (Exception e) { }` — always log or rethrow
- Do NOT use `e.printStackTrace()` — use the logger
- Do NOT log full exception inside `warn` (use `warn` without stack trace, `error` with)
- Do NOT expose internal exception messages to API clients — use error codes
- Do NOT log PII (personal identifiable information) or credentials
