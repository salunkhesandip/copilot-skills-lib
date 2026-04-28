# REST API Design

## URL Conventions

| Rule | Good | Bad |
|------|------|-----|
| Use nouns, not verbs | `/employees` | `/getEmployees` |
| Plural resource names | `/employees` | `/employee` |
| Lowercase, hyphens | `/job-titles` | `/JobTitles` |
| Sub-resources | `/employees/{id}/addresses` | `/getEmployeeAddresses` |
| Query params for filtering | `/employees?status=ACTIVE&page=0` | `/activeEmployees` |

## HTTP Method Mapping

| Method | Path | Controller Annotation | Purpose | Success Code |
|--------|------|-----------------------|---------|-------------|
| GET | `/employees` | `@GetMapping` | List (paginated) | 200 |
| GET | `/employees/{id}` | `@GetMapping("/{id}")` | Get one | 200 |
| POST | `/employees` | `@PostMapping` | Create | 201 + Location |
| PUT | `/employees/{id}` | `@PutMapping("/{id}")` | Full replace | 200 |
| PATCH | `/employees/{id}` | `@PatchMapping("/{id}")` | Partial update | 200 |
| DELETE | `/employees/{id}` | `@DeleteMapping("/{id}")` | Delete | 204 |

## Controller Template

```java
@RestController
@RequestMapping("/api/employees")
@RequiredArgsConstructor
@Validated
public class EmployeeController {

    private final EmployeeService employeeService;

    @GetMapping
    public ResponseEntity<Page<EmployeeResponse>> findAll(
            @PageableDefault(size = 20, sort = "lastName") Pageable pageable) {
        return ResponseEntity.ok(employeeService.findAll(pageable));
    }

    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(employeeService.findById(id));
    }

    @PostMapping
    public ResponseEntity<EmployeeResponse> create(
            @Valid @RequestBody EmployeeRequest request) {
        var created = employeeService.create(request);
        var location = URI.create("/api/employees/" + created.id());
        return ResponseEntity.created(location).body(created);
    }

    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> update(
            @PathVariable Long id,
            @Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(employeeService.update(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        employeeService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Request Validation

```java
public record EmployeeRequest(
    @NotBlank(message = "First name is required")
    @Size(max = 100)
    String firstName,

    @NotBlank(message = "Last name is required")
    @Size(max = 100)
    String lastName,

    @NotNull @Email(message = "Valid email required")
    String email,

    @NotNull @DecimalMin("0.00")
    BigDecimal salary
) { }
```

## Pagination Response

Return `Page<T>` directly — Spring serializes it with `content`, `totalElements`, `totalPages`, etc.

```json
{
  "content": [ { "id": 1, "firstName": "Alice" } ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 20,
  "last": true
}
```

## API Versioning

Use URL versioning for breaking changes:
```
/api/v1/employees   →  stable
/api/v2/employees   →  new contract
```

## Security Headers (Production)

Add via `SecurityFilterChain` or Spring Security defaults:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security` (HTTPS only)

## Anti-patterns

- Do NOT expose internal IDs in paths if they reveal business logic
- Do NOT return `200 OK` for creation — use `201 Created` with `Location` header
- Do NOT use `@RequestMapping` at method level — use specific annotations
- Do NOT leak stack traces in error responses — use `@ControllerAdvice`
- Do NOT return JPA entities directly — always use DTOs/records
