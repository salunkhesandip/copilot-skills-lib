# Oracle Transaction Management

## Transaction Fundamentals

Oracle transactions start implicitly with the first DML statement and end with an explicit `COMMIT` or `ROLLBACK`. DDL statements (`CREATE`, `ALTER`, `DROP`) issue an implicit commit before and after.

```sql
-- Explicit transaction control
BEGIN
    UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        RAISE;
END;
/
```

## SAVEPOINT

Use savepoints to partially roll back within a transaction.

```sql
BEGIN
    INSERT INTO orders (order_id, customer_id) VALUES (orders_seq.NEXTVAL, 101);
    SAVEPOINT sp_order_inserted;

    INSERT INTO order_items (order_id, product_id, qty) VALUES (orders_seq.CURRVAL, 5, 2);
    SAVEPOINT sp_items_inserted;

    -- Something goes wrong with payment
    ROLLBACK TO sp_order_inserted;   -- Undo items, keep order insert

    -- Process alternative payment...
    COMMIT;
END;
/
```

## Locking

### Row-Level Locking (SELECT ... FOR UPDATE)

```sql
-- Lock rows before modifying (prevents lost updates)
SELECT employee_id, salary
FROM   employees
WHERE  department_id = 10
FOR UPDATE;                   -- waits indefinitely

-- NOWAIT — fail immediately if locked
SELECT employee_id, salary
FROM   employees
WHERE  employee_id = 100
FOR UPDATE NOWAIT;            -- raises ORA-00054 if locked

-- WAIT n — wait up to n seconds
SELECT employee_id, salary
FROM   employees
WHERE  employee_id = 100
FOR UPDATE WAIT 5;

-- SKIP LOCKED — skip locked rows (queue processing pattern)
SELECT order_id, status
FROM   order_queue
WHERE  status = 'PENDING'
FOR UPDATE SKIP LOCKED
FETCH FIRST 10 ROWS ONLY;
```

### Table-Level Lock

```sql
-- Exclusive lock on the table (rare — only for bulk operations)
LOCK TABLE employees IN EXCLUSIVE MODE NOWAIT;
```

## Isolation Levels

Oracle supports two isolation levels:

| Level | Behavior | Usage |
|-------|----------|-------|
| `READ COMMITTED` (default) | Each statement sees a consistent snapshot at statement start | Most OLTP workloads |
| `SERIALIZABLE` | Transaction sees a consistent snapshot from its start; conflicts raise ORA-08177 | Financial consistency requirements |

```sql
-- Set isolation level for a session
ALTER SESSION SET ISOLATION_LEVEL = SERIALIZABLE;

-- Or per transaction (must be first statement)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## Autonomous Transactions

Use `PRAGMA AUTONOMOUS_TRANSACTION` for logging/auditing that must commit independently of the calling transaction.

```sql
CREATE OR REPLACE PROCEDURE log_error(
    p_proc_name IN VARCHAR2,
    p_error_msg IN VARCHAR2
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    INSERT INTO error_log (logged_at, proc_name, error_msg)
    VALUES (SYSTIMESTAMP, p_proc_name, p_error_msg);
    COMMIT;  -- commits only the autonomous transaction
END log_error;
/
```

## Deadlock Prevention

```sql
-- Always lock multiple resources in a consistent order (alphabetical or by ID)
-- BAD: Session A locks Account 1 then 2; Session B locks Account 2 then 1 → deadlock
-- GOOD: Both sessions lock in ascending account_id order

SELECT account_id, balance
FROM   accounts
WHERE  account_id IN (1, 2)
ORDER BY account_id           -- ensures consistent lock order
FOR UPDATE;
```

## Optimistic Locking (Application-Level)

Avoid long-held locks by using a `VERSION` column.

```sql
-- Read
SELECT employee_id, salary, version FROM employees WHERE employee_id = :id;

-- Update (fails if another session updated first)
UPDATE employees
SET    salary  = :new_salary,
       version = version + 1
WHERE  employee_id = :id
AND    version     = :expected_version;

-- Check rows affected
IF SQL%ROWCOUNT = 0 THEN
    RAISE_APPLICATION_ERROR(-20100, 'Optimistic lock conflict — record was modified');
END IF;
```

## Transaction Best Practices

| Rule | Reason |
|------|--------|
| Keep transactions short | Reduces lock contention and undo segment usage |
| `COMMIT` after each logical unit of work | Frees locks promptly |
| Always `ROLLBACK` in `EXCEPTION WHEN OTHERS` | Prevents partial data corruption |
| Never commit inside a loop processing millions of rows without batch checkpoints | Avoids ORA-01555 (snapshot too old) |
| Use `SELECT ... FOR UPDATE` before modifying a row in PL/SQL | Prevents lost updates |
| Never use `COMMIT` in triggers | Causes ORA-04092 |
| Use `PRAGMA AUTONOMOUS_TRANSACTION` only for logging | Misuse hides uncommitted data from the caller |

## Batch DML with Bulk Collect and FORALL

```sql
DECLARE
    TYPE emp_id_tab IS TABLE OF employees.employee_id%TYPE;
    v_emp_ids emp_id_tab;
    v_batch_size CONSTANT PLS_INTEGER := 1000;
    v_offset     PLS_INTEGER := 0;
BEGIN
    LOOP
        SELECT employee_id
        BULK COLLECT INTO v_emp_ids
        FROM employees
        WHERE status = 'INACTIVE'
        ORDER BY employee_id
        OFFSET v_offset ROWS FETCH NEXT v_batch_size ROWS ONLY;

        EXIT WHEN v_emp_ids.COUNT = 0;

        FORALL i IN 1..v_emp_ids.COUNT
            DELETE FROM employees WHERE employee_id = v_emp_ids(i);

        COMMIT;                      -- commit each batch
        v_offset := v_offset + v_batch_size;
    END LOOP;
END;
/
```
