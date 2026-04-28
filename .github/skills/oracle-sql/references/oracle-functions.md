# Oracle-Specific Functions & Syntax

## Date & Time Functions

```sql
-- Current date/time
SYSDATE          -- server date+time (no timezone)
SYSTIMESTAMP     -- server date+time with fractional seconds and timezone
CURRENT_DATE     -- session date (timezone-aware)
CURRENT_TIMESTAMP

-- Date arithmetic
SYSDATE + 1                          -- add 1 day
SYSDATE - 30                         -- subtract 30 days
ADD_MONTHS(SYSDATE, 6)               -- add 6 months
LAST_DAY(SYSDATE)                    -- last day of current month
NEXT_DAY(SYSDATE, 'MONDAY')          -- next Monday
MONTHS_BETWEEN(DATE '2025-01-01', SYSDATE)

-- Truncate/round dates
TRUNC(SYSDATE)                       -- midnight today
TRUNC(SYSDATE, 'MM')                 -- first of month
TRUNC(SYSDATE, 'YYYY')               -- Jan 1 of year
ROUND(SYSDATE, 'MM')                 -- round to nearest month

-- Formatting
TO_DATE('2024-12-31', 'YYYY-MM-DD')
TO_CHAR(SYSDATE, 'DD-MON-YYYY HH24:MI:SS')
TO_TIMESTAMP('2024-12-31 23:59:59', 'YYYY-MM-DD HH24:MI:SS')
```

## String Functions

```sql
-- Concatenation (prefer || over CONCAT for multiple operands)
first_name || ' ' || last_name

SUBSTR(string, start, length)         -- 1-based index
INSTR(string, substring, start, nth)  -- find position
LENGTH(string)                        -- character count
UPPER(string) / LOWER(string) / INITCAP(string)
TRIM(string) / LTRIM(string) / RTRIM(string)
LPAD(string, width, char) / RPAD(string, width, char)
REPLACE(string, old, new)
REGEXP_REPLACE(string, pattern, replacement)  -- regex replace
REGEXP_SUBSTR(string, pattern, start, nth)    -- extract with regex
REGEXP_LIKE(string, pattern)                  -- boolean regex test (WHERE clause)

-- Useful string patterns
WHERE REGEXP_LIKE(email, '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
```

## Analytical (Window) Functions

```sql
-- Ranking
SELECT employee_id,
       department_id,
       salary,
       RANK()       OVER (PARTITION BY department_id ORDER BY salary DESC) AS rank_in_dept,
       DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dense_rank,
       ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS row_num,
       NTILE(4)     OVER (ORDER BY salary)                                  AS quartile
FROM   employees;

-- Running totals and moving averages
SELECT employee_id,
       hire_date,
       salary,
       SUM(salary)  OVER (ORDER BY hire_date ROWS UNBOUNDED PRECEDING) AS running_total,
       AVG(salary)  OVER (ORDER BY hire_date ROWS 2 PRECEDING)         AS moving_avg_3
FROM   employees;

-- LAG / LEAD — access previous/next row
SELECT employee_id,
       salary,
       LAG(salary,  1, 0) OVER (ORDER BY hire_date) AS prev_salary,
       LEAD(salary, 1, 0) OVER (ORDER BY hire_date) AS next_salary
FROM   employees;

-- FIRST_VALUE / LAST_VALUE
SELECT department_id,
       employee_id,
       salary,
       FIRST_VALUE(salary) OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_max
FROM   employees;
```

## Hierarchical Queries (CONNECT BY)

```sql
-- Employee org chart — walk from root down
SELECT LEVEL,
       LPAD(' ', (LEVEL - 1) * 4) || first_name AS org_chart,
       employee_id,
       manager_id
FROM   employees
START WITH manager_id IS NULL          -- root nodes
CONNECT BY PRIOR employee_id = manager_id  -- parent → child
ORDER SIBLINGS BY last_name;

-- CONNECT_BY_PATH — full path string
SELECT CONNECT_BY_PATH(first_name, '/') AS path,
       employee_id
FROM   employees
START WITH manager_id IS NULL
CONNECT BY PRIOR employee_id = manager_id;

-- SYS_CONNECT_BY_PATH alternative for comma-separated list
SELECT employee_id,
       LTRIM(SYS_CONNECT_BY_PATH(first_name, ','), ',') AS hierarchy_path
FROM employees
START WITH manager_id IS NULL
CONNECT BY PRIOR employee_id = manager_id;
```

## DECODE and CASE

```sql
-- CASE (preferred — ANSI standard, more readable)
SELECT first_name,
       salary,
       CASE
           WHEN salary < 30000 THEN 'Low'
           WHEN salary < 70000 THEN 'Mid'
           ELSE 'High'
       END AS salary_band
FROM   employees;

-- Simple CASE
SELECT CASE job_id
           WHEN 'IT_PROG' THEN 'Engineering'
           WHEN 'SA_MAN'  THEN 'Sales'
           ELSE 'Other'
       END AS department_label
FROM   employees;

-- DECODE (Oracle legacy — avoid in new code)
SELECT DECODE(status, 'A', 'Active', 'I', 'Inactive', 'Unknown') FROM employees;
```

## DUAL Table

```sql
-- Use DUAL for expressions that don't need a table
SELECT SYSDATE, USER, SYSTIMESTAMP FROM DUAL;
SELECT employees_seq.NEXTVAL FROM DUAL;
SELECT TO_DATE('2024-01-01', 'YYYY-MM-DD') FROM DUAL;
```

## ROWID and ROWNUM

```sql
-- ROWNUM — assigned before ORDER BY (use subquery to order first)
SELECT * FROM (SELECT * FROM employees ORDER BY salary DESC)
WHERE ROWNUM <= 5;

-- ROWID — physical row address; useful for fast single-row operations
DELETE FROM employees WHERE ROWID = 'AAAXXzAAEAAAACXAAA';

-- Deduplicate using ROWID (keep lowest ROWID)
DELETE FROM employees
WHERE ROWID NOT IN (
    SELECT MIN(ROWID) FROM employees GROUP BY email
);
```

## Sequences

```sql
-- Create
CREATE SEQUENCE employees_seq
    START WITH 1000
    INCREMENT BY 1
    NOCACHE             -- or CACHE 20 for performance
    NOCYCLE;

-- Use
INSERT INTO employees (employee_id, ...) VALUES (employees_seq.NEXTVAL, ...);
SELECT employees_seq.CURRVAL FROM DUAL;  -- current session value after NEXTVAL
```

## PIVOT and UNPIVOT

```sql
-- PIVOT — rows to columns
SELECT *
FROM (SELECT department_id, job_id, salary FROM employees)
PIVOT (
    AVG(salary)
    FOR job_id IN ('IT_PROG' AS it, 'SA_MAN' AS sales, 'HR_REP' AS hr)
);

-- UNPIVOT — columns to rows
SELECT employee_id, contact_type, contact_value
FROM employees
UNPIVOT (
    contact_value FOR contact_type IN (email AS 'EMAIL', phone AS 'PHONE')
);
```
