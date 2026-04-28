# Java Coding Standards & Patterns

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Class/Interface | `UpperCamelCase` | `EmployeeService` |
| Method | `lowerCamelCase` verb | `findById()`, `calculateSalary()` |
| Variable | `lowerCamelCase` | `employeeCount` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Package | all lowercase, dots | `com.example.employee` |
| Test class | `<ClassUnderTest>Test` | `EmployeeServiceTest` |

## Immutability & Records (Java 16+)

Prefer **records** for DTOs and value objects — they are immutable by default:

```java
public record EmployeeRequest(
    @NotBlank String firstName,
    @NotBlank String lastName,
    @Email String email,
    @Positive BigDecimal salary
) { }

public record EmployeeResponse(
    Long id,
    String firstName,
    String lastName,
    String email,
    BigDecimal salary,
    LocalDateTime createdAt
) { }
```

## Collections & Streams

```java
// Prefer streams over imperative loops for transformation
List<String> names = employees.stream()
    .filter(e -> e.isActive())
    .map(Employee::getFullName)
    .sorted()
    .toList();   // Java 16+, returns unmodifiable list

// Use Map.of / List.of for small immutable collections
Map<String, Integer> codes = Map.of("ADMIN", 1, "USER", 2);
```

## Optional

```java
// DO: use Optional for return types that may be absent
public Optional<Employee> findByEmail(String email) { ... }

// DO: chain safely
String name = findByEmail(email)
    .map(Employee::getFullName)
    .orElse("Unknown");

// DON'T: return Optional from setters or method parameters
// DON'T: call .get() without isPresent() check
```

## Interface Design

```java
// Prefer interfaces for service contracts
public interface EmployeeService {
    EmployeeResponse create(EmployeeRequest request);
    EmployeeResponse findById(Long id);
    List<EmployeeResponse> findAll(Pageable pageable);
    EmployeeResponse update(Long id, EmployeeRequest request);
    void delete(Long id);
}

@Service
@RequiredArgsConstructor
public class EmployeeServiceImpl implements EmployeeService { ... }
```

## Generics & Type Safety

```java
// Use bounded wildcards for flexibility
public <T extends Comparable<T>> T findMax(List<T> items) { ... }

// Avoid raw types — always parameterize
List<Employee> employees = new ArrayList<>();   // not List employees
```

## Null Safety

- Use `@NonNull` / `@Nullable` (from Lombok or Spring) to document intent
- Validate at system boundaries (controller inputs, external data)
- Use `Objects.requireNonNull()` for mandatory constructor args

```java
public EmployeeServiceImpl(EmployeeRepository repository) {
    this.repository = Objects.requireNonNull(repository, "repository must not be null");
}
```

## Enums

```java
public enum EmployeeStatus {
    ACTIVE, INACTIVE, ON_LEAVE;

    public boolean isWorking() {
        return this == ACTIVE;
    }
}
```

## Code Style Rules

- Max line length: **120 characters**
- Use `var` for local variables when type is obvious from the right-hand side
- Prefer `switch` expressions (Java 14+) over chains of `if-else`
- Always use braces `{}` for `if`/`for`/`while` blocks
- One blank line between methods; two blank lines between top-level declarations
