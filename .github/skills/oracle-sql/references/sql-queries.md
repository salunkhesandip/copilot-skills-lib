# Oracle SQL Query Writing & Optimization

## SELECT Best Practices

```sql
-- Always specify columns; never use SELECT * in production code
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       d.department_name
FROM   employees e
JOIN   departments d ON d.department_id = e.department_id
WHERE  e.hire_date >= DATE '2020-01-01'
ORDER BY e.last_name, e.first_name;
```

## JOIN Types

```sql
-- Inner join (most common)
SELECT e.first_name, d.department_name
FROM   employees e
INNER JOIN departments d ON d.department_id = e.department_id;

-- Left outer join — include employees without a department
SELECT e.first_name, d.department_name
FROM   employees e
LEFT JOIN departments d ON d.department_id = e.department_id;

-- Self join
SELECT m.first_name AS manager, e.first_name AS employee
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id;
```

## Subqueries vs. CTEs

Prefer **CTEs** (WITH clause) for readability; use inline views for simple single-use subqueries.

```sql
-- CTE (preferred for complex queries)
WITH dept_salaries AS (
    SELECT department_id,
           AVG(salary)   AS avg_salary,
           MAX(salary)   AS max_salary
    FROM   employees
    GROUP BY department_id
)
SELECT d.department_name,
       ds.avg_salary,
       ds.max_salary
FROM   departments d
JOIN   dept_salaries ds ON ds.department_id = d.department_id
ORDER BY ds.avg_salary DESC;
```

## Filtering & NULL Handling

```sql
-- NULL comparisons must use IS NULL / IS NOT NULL (never = NULL)
WHERE manager_id IS NULL

-- NVL — replace NULL with a default
SELECT NVL(commission_pct, 0) FROM employees;

-- NVL2 — different values for NULL vs NOT NULL
SELECT NVL2(commission_pct, salary * commission_pct, 0) AS bonus FROM employees;

-- COALESCE — first non-null (ANSI standard, preferred)
SELECT COALESCE(phone_mobile, phone_home, 'No phone') FROM employees;

-- NULLIF — returns NULL if two expressions are equal
SELECT NULLIF(budget, 0) FROM projects;  -- avoids division by zero
```

## ROWNUM and Pagination

```sql
-- Limit result set (Oracle 12c+: preferred FETCH FIRST)
SELECT employee_id, first_name
FROM   employees
ORDER BY employee_id
FETCH FIRST 10 ROWS ONLY;

-- Offset pagination (Oracle 12c+)
SELECT employee_id, first_name
FROM   employees
ORDER BY employee_id
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;

-- Legacy ROWNUM (Oracle 11g and below)
SELECT *
FROM  (SELECT e.*, ROWNUM rn FROM employees e WHERE ROWNUM <= 30)
WHERE  rn > 20;
```

## MERGE (Upsert)

```sql
MERGE INTO employees tgt
USING (SELECT 101 AS employee_id, 'Alice' AS first_name FROM dual) src
ON (tgt.employee_id = src.employee_id)
WHEN MATCHED THEN
    UPDATE SET tgt.first_name = src.first_name
WHEN NOT MATCHED THEN
    INSERT (employee_id, first_name)
    VALUES (src.employee_id, src.first_name);
```

## Anti-patterns

- Avoid `SELECT *` — breaks when columns are added/reordered
- Avoid functions on indexed columns in WHERE: `WHERE UPPER(name) = 'ALICE'` — prevents index use; create a function-based index instead
- Avoid implicit conversions: `WHERE employee_id = '100'` — always match data types
- Avoid NOT IN with NULLs: `WHERE id NOT IN (SELECT mgr_id FROM emp)` — returns no rows if any mgr_id is NULL; use NOT EXISTS instead
- Avoid correlated subqueries in SELECT list for large result sets — use JOINs or analytical functions
