# Oracle Schema Design & DDL Conventions

## Table Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Table | Plural noun, UPPER_SNAKE | `EMPLOYEES`, `DEPARTMENTS` |
| Column | Singular noun, UPPER_SNAKE | `EMPLOYEE_ID`, `LAST_NAME` |
| Primary key | `<table_singular>_ID` | `EMPLOYEE_ID` |
| Foreign key column | Same as referenced PK | `DEPARTMENT_ID` references `DEPARTMENTS.DEPARTMENT_ID` |
| Audit columns | `CREATED_AT`, `UPDATED_AT`, `CREATED_BY`, `UPDATED_BY` | — |
| Soft delete | `IS_DELETED NUMBER(1,0)`, `DELETED_AT TIMESTAMP` | — |
| Sequence | `<TABLE_SINGULAR>_SEQ` | `EMPLOYEES_SEQ` |
| Index | `IDX_<TABLE>_<COLUMNS>` | `IDX_EMP_DEPT_ID` |
| Unique index | `UQ_<TABLE>_<COLUMNS>` | `UQ_EMP_EMAIL` |
| Foreign key constraint | `FK_<CHILD>_<PARENT>` | `FK_EMP_DEPT` |
| Check constraint | `CK_<TABLE>_<CONDITION>` | `CK_EMP_SALARY_POS` |

## Table Template

```sql
CREATE TABLE employees (
    -- Primary key
    employee_id    NUMBER(10)       NOT NULL,

    -- Business columns
    first_name     VARCHAR2(100)    NOT NULL,
    last_name      VARCHAR2(100)    NOT NULL,
    email          VARCHAR2(255)    NOT NULL,
    phone          VARCHAR2(20),
    hire_date      DATE             NOT NULL,
    salary         NUMBER(12, 2)    NOT NULL,
    commission_pct NUMBER(4, 2),
    status         VARCHAR2(20)     NOT NULL DEFAULT 'ACTIVE',

    -- Foreign keys
    department_id  NUMBER(10),
    manager_id     NUMBER(10),

    -- Audit columns (always include)
    created_at     TIMESTAMP        NOT NULL DEFAULT SYSTIMESTAMP,
    created_by     VARCHAR2(100)    NOT NULL,
    updated_at     TIMESTAMP,
    updated_by     VARCHAR2(100),
    version        NUMBER(10)       NOT NULL DEFAULT 1,  -- optimistic locking

    -- Constraints
    CONSTRAINT pk_employees         PRIMARY KEY (employee_id),
    CONSTRAINT uq_emp_email         UNIQUE (email),
    CONSTRAINT fk_emp_dept          FOREIGN KEY (department_id)
                                    REFERENCES departments (department_id),
    CONSTRAINT fk_emp_manager       FOREIGN KEY (manager_id)
                                    REFERENCES employees (employee_id),
    CONSTRAINT ck_emp_salary_pos    CHECK (salary > 0),
    CONSTRAINT ck_emp_status        CHECK (status IN ('ACTIVE', 'INACTIVE', 'ON_LEAVE'))
)
TABLESPACE users
STORAGE (INITIAL 64K NEXT 64K);

-- Sequence
CREATE SEQUENCE employees_seq
    START WITH 1000
    INCREMENT BY 1
    CACHE 50
    NOCYCLE;

-- Indexes (after table creation)
CREATE INDEX idx_emp_dept_id   ON employees(department_id);
CREATE INDEX idx_emp_manager   ON employees(manager_id);
CREATE INDEX idx_emp_email     ON employees(email);          -- redundant if UQ exists
CREATE INDEX idx_emp_status    ON employees(status, hire_date);
```

## Data Types

| Use Case | Recommended Type |
|----------|-----------------|
| Surrogate key / ID | `NUMBER(10)` |
| Short string (name, code) | `VARCHAR2(100)` |
| Long text | `VARCHAR2(4000)` or `CLOB` |
| Monetary amount | `NUMBER(18, 2)` |
| Boolean flag | `NUMBER(1, 0)` with `CHECK (col IN (0, 1))` |
| Date only | `DATE` |
| Date + time + timezone | `TIMESTAMP WITH TIME ZONE` |
| Large binary | `BLOB` |
| Large text | `CLOB` |

**Avoid**: `CHAR` (padded, equality traps), `FLOAT` (imprecise), `LONG` (deprecated), `DATE` for timestamp-only storage when precision matters.

## ALTER TABLE Patterns

```sql
-- Add column (always nullable or with DEFAULT — never NOT NULL without DEFAULT)
ALTER TABLE employees ADD (middle_name VARCHAR2(100));
ALTER TABLE employees ADD (is_active NUMBER(1,0) DEFAULT 1 NOT NULL);

-- Modify column
ALTER TABLE employees MODIFY (phone VARCHAR2(30));

-- Add constraint
ALTER TABLE employees ADD CONSTRAINT ck_emp_comm CHECK (commission_pct BETWEEN 0 AND 1);

-- Drop constraint
ALTER TABLE employees DROP CONSTRAINT ck_emp_comm;

-- Rename column (Oracle 9i+)
ALTER TABLE employees RENAME COLUMN phone TO phone_primary;

-- Add index to FK column (do this for every FK)
CREATE INDEX idx_emp_dept_fk ON employees(department_id);
```

## Views

```sql
-- Read-only view
CREATE OR REPLACE VIEW active_employees_v AS
SELECT employee_id,
       first_name || ' ' || last_name AS full_name,
       email,
       department_id,
       salary
FROM   employees
WHERE  status = 'ACTIVE';

-- Force view creation even if base table doesn't exist yet
CREATE OR REPLACE FORCE VIEW pending_review_v AS
SELECT * FROM new_table WHERE review_status = 'PENDING';
```

## Triggers (Use Minimally)

```sql
-- Auto-populate audit columns
CREATE OR REPLACE TRIGGER trg_employees_bi
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.employee_id IS NULL THEN
        :NEW.employee_id := employees_seq.NEXTVAL;
    END IF;
    :NEW.created_at := SYSTIMESTAMP;
    :NEW.created_by := SYS_CONTEXT('USERENV', 'SESSION_USER');
    :NEW.version    := 1;
END;
/

CREATE OR REPLACE TRIGGER trg_employees_bu
BEFORE UPDATE ON employees
FOR EACH ROW
BEGIN
    :NEW.updated_at := SYSTIMESTAMP;
    :NEW.updated_by := SYS_CONTEXT('USERENV', 'SESSION_USER');
    :NEW.version    := :OLD.version + 1;
END;
/
```

## Schema Anti-patterns

- Do NOT use `NUMBER` without precision — use explicit `NUMBER(10)` or `NUMBER(18,2)`
- Do NOT add `NOT NULL` columns without `DEFAULT` to existing tables (ORA-01758)
- Do NOT use reserved words as column names (`DATE`, `COMMENT`, `LEVEL`, `ROWNUM`)
- Do NOT create tables without a primary key
- Do NOT skip FK indexes — causes lock contention on parent deletes
- Do NOT use `CHAR` for variable-length data — it pads with spaces
