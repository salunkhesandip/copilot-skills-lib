# Oracle Index Design & Performance Tuning

## Index Types

| Type | Use Case |
|------|----------|
| B-Tree (default) | Equality and range predicates on high-cardinality columns |
| Bitmap | Low-cardinality columns (status, gender) in data warehouses; NOT OLTP |
| Function-Based | `WHERE UPPER(name) = :v` — index the expression |
| Composite | Multi-column predicates; leading column must be in WHERE |
| Unique | Enforce uniqueness + fast lookup |
| Partial (Filtered) | Index only a subset: `WHERE is_deleted = 0` |

## Creating Indexes

```sql
-- Standard B-Tree
CREATE INDEX idx_emp_email ON employees(email);

-- Unique index
CREATE UNIQUE INDEX idx_emp_email_u ON employees(email);

-- Composite — order matters: most selective / most used first
CREATE INDEX idx_emp_dept_salary ON employees(department_id, salary);

-- Function-based index
CREATE INDEX idx_emp_upper_last ON employees(UPPER(last_name));

-- Partial / conditional index (11g+)
CREATE INDEX idx_emp_active ON employees(employee_id)
WHERE status = 'ACTIVE';

-- Index on foreign key (prevents table lock on parent delete)
CREATE INDEX idx_emp_dept_fk ON employees(department_id);
```

## Reading Execution Plans

```sql
-- Generate and read an execution plan
EXPLAIN PLAN FOR
SELECT e.first_name, d.department_name
FROM   employees e JOIN departments d ON d.department_id = e.department_id
WHERE  e.salary > 80000;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(FORMAT => 'ALL'));
```

**Key operations to watch:**
| Operation | Meaning |
|-----------|---------|
| `TABLE ACCESS FULL` | Full table scan — investigate for large tables |
| `INDEX RANGE SCAN` | Good — using B-Tree index for range |
| `INDEX UNIQUE SCAN` | Optimal — single row lookup |
| `HASH JOIN` | Common for large table joins |
| `NESTED LOOPS` | Common for small/indexed inner tables |
| `SORT MERGE JOIN` | Used when both sides are pre-sorted |

## Hints (Use Sparingly)

```sql
-- Force index use (only when optimizer chooses wrong plan)
SELECT /*+ INDEX(e idx_emp_dept_salary) */ e.first_name
FROM employees e WHERE e.department_id = 10;

-- Force full table scan
SELECT /*+ FULL(e) */ * FROM employees e;

-- Force join method
SELECT /*+ USE_NL(e d) */ e.first_name, d.department_name
FROM employees e JOIN departments d ON d.department_id = e.department_id;
```

## Statistics & Optimizer

```sql
-- Gather fresh statistics (run after bulk loads)
EXEC DBMS_STATS.GATHER_TABLE_STATS('HR', 'EMPLOYEES', CASCADE => TRUE);

-- Gather schema statistics
EXEC DBMS_STATS.GATHER_SCHEMA_STATS('HR');

-- Check stale statistics
SELECT table_name, last_analyzed, num_rows, stale_stats
FROM   dba_tab_statistics
WHERE  owner = 'HR'
ORDER BY last_analyzed;
```

## Query Tuning Checklist

1. **Check indexes** — is there an index on every JOIN column and WHERE predicate?
2. **Avoid functions on indexed columns** in WHERE (use function-based indexes instead)
3. **Check cardinality** — does the optimizer know accurate row counts? (gather stats)
4. **Avoid implicit type conversions** — `WHERE id = '100'` converts VARCHAR to NUMBER
5. **Use bind variables** — prevents hard parsing, improves cursor sharing
6. **Limit rows early** — filter as early as possible; avoid `SELECT *`
7. **Check for missing FK indexes** — can cause TM lock contention on parent DML

## Bind Variables

```sql
-- Always use bind variables in application SQL to prevent hard parsing
-- BAD (literal values cause hard parse on each execution):
SELECT * FROM employees WHERE employee_id = 100;

-- GOOD (bind variable — parsed once, reused):
SELECT * FROM employees WHERE employee_id = :p_emp_id;
```

## Partitioning (Large Tables)

```sql
-- Range partition by date (common for time-series data)
CREATE TABLE orders (
    order_id   NUMBER,
    order_date DATE,
    amount     NUMBER
)
PARTITION BY RANGE (order_date) (
    PARTITION p_2023 VALUES LESS THAN (DATE '2024-01-01'),
    PARTITION p_2024 VALUES LESS THAN (DATE '2025-01-01'),
    PARTITION p_future VALUES LESS THAN (MAXVALUE)
);

-- Partition pruning — query only relevant partition
SELECT * FROM orders WHERE order_date BETWEEN DATE '2024-01-01' AND DATE '2024-12-31';
```

## Monitoring Slow Queries (V$ Views)

```sql
-- Top SQL by elapsed time
SELECT sql_id, elapsed_time/1e6 AS elapsed_secs, executions,
       elapsed_time/NULLIF(executions,0)/1e6 AS avg_secs,
       sql_text
FROM   v$sql
WHERE  elapsed_time > 5000000  -- > 5 seconds total
ORDER BY elapsed_time DESC
FETCH FIRST 20 ROWS ONLY;

-- Active sessions with their SQL
SELECT s.sid, s.username, q.sql_text, s.event, s.seconds_in_wait
FROM   v$session s
JOIN   v$sql q ON q.sql_id = s.sql_id
WHERE  s.status = 'ACTIVE'
AND    s.username IS NOT NULL;
```
