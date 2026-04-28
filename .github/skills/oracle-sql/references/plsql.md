# PL/SQL Procedures & Packages

## Procedure Template

```sql
CREATE OR REPLACE PROCEDURE update_employee_salary(
    p_employee_id  IN  employees.employee_id%TYPE,
    p_new_salary   IN  employees.salary%TYPE,
    p_updated_by   IN  VARCHAR2,
    p_result_code  OUT NUMBER,    -- 0 = success, non-zero = error
    p_result_msg   OUT VARCHAR2
)
AS
    v_old_salary employees.salary%TYPE;
BEGIN
    p_result_code := 0;
    p_result_msg  := 'SUCCESS';

    -- Input validation
    IF p_new_salary <= 0 THEN
        p_result_code := -1;
        p_result_msg  := 'Salary must be positive';
        RETURN;
    END IF;

    -- Fetch and lock the row
    SELECT salary
    INTO   v_old_salary
    FROM   employees
    WHERE  employee_id = p_employee_id
    FOR UPDATE NOWAIT;

    -- Business logic
    UPDATE employees
    SET    salary     = p_new_salary,
           updated_by = p_updated_by,
           updated_at = SYSTIMESTAMP
    WHERE  employee_id = p_employee_id;

    -- Audit log
    INSERT INTO salary_audit (employee_id, old_salary, new_salary, changed_by, changed_at)
    VALUES (p_employee_id, v_old_salary, p_new_salary, p_updated_by, SYSTIMESTAMP);

    COMMIT;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ROLLBACK;
        p_result_code := -2;
        p_result_msg  := 'Employee ' || p_employee_id || ' not found';
    WHEN LOCK_TIME_OUT THEN
        p_result_code := -3;
        p_result_msg  := 'Record is locked by another session';
    WHEN OTHERS THEN
        ROLLBACK;
        p_result_code := SQLCODE;
        p_result_msg  := 'Unexpected error: ' || SQLERRM;
END update_employee_salary;
/
```

## Function Template

```sql
CREATE OR REPLACE FUNCTION get_annual_compensation(
    p_employee_id IN employees.employee_id%TYPE
) RETURN NUMBER
AS
    v_salary         employees.salary%TYPE;
    v_commission_pct employees.commission_pct%TYPE;
BEGIN
    SELECT salary, NVL(commission_pct, 0)
    INTO   v_salary, v_commission_pct
    FROM   employees
    WHERE  employee_id = p_employee_id;

    RETURN v_salary * 12 * (1 + v_commission_pct);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RETURN NULL;
END get_annual_compensation;
/
```

## Package Structure

```sql
-- Package Specification (public interface)
CREATE OR REPLACE PACKAGE employee_pkg AS

    -- Public types
    TYPE employee_rec IS RECORD (
        employee_id  employees.employee_id%TYPE,
        full_name    VARCHAR2(200),
        salary       employees.salary%TYPE
    );
    TYPE employee_tab IS TABLE OF employee_rec;

    -- Public procedures and functions
    PROCEDURE hire(
        p_first_name IN VARCHAR2,
        p_last_name  IN VARCHAR2,
        p_email      IN VARCHAR2,
        p_salary     IN NUMBER,
        p_emp_id     OUT NUMBER
    );

    FUNCTION get_headcount(p_department_id IN NUMBER) RETURN NUMBER;

    FUNCTION get_department_employees(p_department_id IN NUMBER)
        RETURN employee_tab PIPELINED;

END employee_pkg;
/

-- Package Body (implementation)
CREATE OR REPLACE PACKAGE BODY employee_pkg AS

    -- Private constant
    c_min_salary CONSTANT NUMBER := 20000;

    PROCEDURE hire(
        p_first_name IN VARCHAR2,
        p_last_name  IN VARCHAR2,
        p_email      IN VARCHAR2,
        p_salary     IN NUMBER,
        p_emp_id     OUT NUMBER
    ) AS
    BEGIN
        IF p_salary < c_min_salary THEN
            RAISE_APPLICATION_ERROR(-20001,
                'Salary ' || p_salary || ' is below minimum ' || c_min_salary);
        END IF;

        INSERT INTO employees (employee_id, first_name, last_name, email, salary, hire_date)
        VALUES (employees_seq.NEXTVAL, p_first_name, p_last_name, p_email, p_salary, SYSDATE)
        RETURNING employee_id INTO p_emp_id;

        COMMIT;
    END hire;

    FUNCTION get_headcount(p_department_id IN NUMBER) RETURN NUMBER AS
        v_count NUMBER;
    BEGIN
        SELECT COUNT(*) INTO v_count
        FROM employees WHERE department_id = p_department_id;
        RETURN v_count;
    END get_headcount;

    FUNCTION get_department_employees(p_department_id IN NUMBER)
        RETURN employee_tab PIPELINED AS
        v_rec employee_rec;
    BEGIN
        FOR r IN (SELECT employee_id, first_name || ' ' || last_name AS full_name, salary
                  FROM employees WHERE department_id = p_department_id) LOOP
            v_rec.employee_id := r.employee_id;
            v_rec.full_name   := r.full_name;
            v_rec.salary      := r.salary;
            PIPE ROW(v_rec);
        END LOOP;
    END get_department_employees;

END employee_pkg;
/
```

## Exception Handling Patterns

```sql
-- User-defined exception
DECLARE
    e_invalid_salary EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_invalid_salary, -20001);
BEGIN
    employee_pkg.hire('A', 'B', 'a@b.com', 100, :v_id);
EXCEPTION
    WHEN e_invalid_salary THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

## Cursor Best Practices

```sql
-- Prefer cursor FOR loop over explicit open/fetch/close
BEGIN
    FOR emp IN (SELECT employee_id, first_name FROM employees WHERE salary > 50000) LOOP
        DBMS_OUTPUT.PUT_LINE(emp.employee_id || ': ' || emp.first_name);
    END LOOP;
END;
/

-- Parameterized cursor for reusability
DECLARE
    CURSOR c_dept_emp(p_dept_id NUMBER) IS
        SELECT employee_id, salary FROM employees WHERE department_id = p_dept_id;
BEGIN
    FOR rec IN c_dept_emp(10) LOOP
        NULL; -- process rec
    END LOOP;
END;
/
```

## Naming Conventions

| Element | Prefix/Convention |
|---------|------------------|
| Procedure param (IN) | `p_` |
| Procedure param (OUT) | `p_` or `o_` |
| Local variable | `v_` |
| Constant | `c_` |
| Cursor | `c_` |
| Exception | `e_` |
| Package | `_pkg` suffix |
| Type | `_rec`, `_tab`, `_t` suffix |
