# Unit 2: Practice Questions - SQL*Plus & PL/SQL

---

## 📋 EXAM 2024 & 2025 - One Mark Questions

### April 2024 (Direct Answers):
1. **FOR EACH ROW is used in** → Row-level trigger
2. **Default mode if parameter in Procedure/Function** → IN mode
3. **%ISFOUND is used to check** → Whether rows were fetched successfully
4. **What is exception?** → Runtime error during execution
5. **List system events in triggers** → LOGON, LOGOFF, STARTUP, SHUTDOWN, SERVERERROR
6. **SQL statement to drop trigger** → `DROP TRIGGER trigger_name;`
7. **Extension of data files in Oracle** → .dbf

### April 2025 (Direct Answers):
1. **Write SQL statement to put tablespace offline** → `ALTER TABLESPACE name OFFLINE;`
2. **%ISOPEN is used to check** → Whether cursor is open
3. **Contents of discard file in SQL*Loader** → Records that didn't meet criteria
4. **Name of default backup file in EXP command** → expdat.dmp
5. **List system events in Triggers** → LOGON, LOGOFF, STARTUP, SHUTDOWN, SERVERERROR
6. **Write SQL statement to drop package body** → `DROP PACKAGE BODY package_name;`

---

## Multiple Choice Questions

### Q1. What is a CURSOR in PL/SQL?
- A) A type of variable
- B) A pointer to result set ✅
- C) A loop counter
- D) An exception handler

### Q2. Which is NOT a PL/SQL composite data type?
- A) RECORD
- B) VARRAY
- C) TABLE
- D) CURSOR ✅

### Q3. What is the correct syntax for explicit cursor?
- A) CURSOR emp_cur IS SELECT * FROM employees;
- B) CURSOR emp_cur IS SELECT * FROM employees WHERE dept_id=10; ✅
- C) CREATE CURSOR emp_cur FOR employees;
- D) DECLARE emp_cur CURSOR FOR employees;

### Q4. What is a TRIGGER in Oracle?
- A) A scheduled job
- B) Event-driven program ✅
- C) A backup process
- D) A user account

### Q5. Which trigger fires BEFORE INSERT?
- A) AFTER INSERT
- B) BEFORE INSERT ✅
- C) INSTEAD OF INSERT
- D) FOR INSERT

---

## Short Answer Questions

### Q6. Explain Cursor and Exception Handling (Exam 2024 - 5 marks)

**Answer:**

**Cursor:**
- Pointer to result set for row-by-row processing
- **Implicit Cursor**: Automatic (for loops, DML)
- **Explicit Cursor**: Manual (DECLARE, OPEN, FETCH, CLOSE)
- **Attributes**: %FOUND, %NOTFOUND, %ROWCOUNT, %ISOPEN

```sql
DECLARE
  CURSOR emp_cur IS SELECT emp_name FROM employees;
  v_name employees.emp_name%TYPE;
BEGIN
  OPEN emp_cur;
  FETCH emp_cur INTO v_name;
  CLOSE emp_cur;
END;
```

**Exception Handling:**
- Errors during execution
- **Types**: Predefined (NO_DATA_FOUND, TOO_MANY_ROWS) and User-defined
- **Structure**: EXCEPTION block with WHEN clauses

```sql
BEGIN
  SELECT emp_name INTO v_name FROM employees WHERE emp_id = 100;
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    DBMS_OUTPUT.PUT_LINE('Not found');
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
```

### Q7. What is Procedure? Explain how procedure can return value.

**Answer:**
- Procedure is a named PL/SQL block that performs specific task
- Can return values via OUT or IN OUT parameters

```sql
CREATE OR REPLACE PROCEDURE get_salary(
  p_emp_id IN NUMBER,
  p_salary OUT NUMBER
) AS
BEGIN
  SELECT salary INTO p_salary FROM employees WHERE emp_id = p_emp_id;
END;
/

-- Execute
DECLARE
  v_sal NUMBER;
BEGIN
  get_salary(100, v_sal);
  DBMS_OUTPUT.PUT_LINE('Salary: ' || v_sal);
END;
```

### Q8. Explain architecture of Oracle Enterprise Manager (Exam 2025 - 5 marks)

**Answer:**
```
┌─────────────────────┐
│   Browser (Client)  │  https://hostname:1159/em
└─────────┬───────────┘
          │ HTTP/HTTPS
          ↓
┌─────────────────────┐
│  Management Service │  Central console
│       (OMS)         │
└─────────┬───────────┘
          │
    ┌─────┴─────┐
    ↓           ↓
┌───────┐   ┌───────┐
│ Agent │   │ Agent │  Collects data from DB
└───┬───┘   └───┬───┘
    ↓           ↓
┌───────┐   ┌───────┐
│  DB1  │   │  DB2  │
└───────┘   └───────┘
```

---

## Practical Questions

### Q9. Create a package for Fibonacci series (Exam 2024 - 5 marks)

**Answer:**
```sql
-- Package Specification
CREATE OR REPLACE PACKAGE fib_pkg AS
  PROCEDURE generate_fib(n NUMBER);
END fib_pkg;
/

-- Package Body
CREATE OR REPLACE PACKAGE BODY fib_pkg AS
  PROCEDURE generate_fib(n NUMBER) IS
    a NUMBER := 0;
    b NUMBER := 1;
    c NUMBER;
  BEGIN
    DBMS_OUTPUT.PUT_LINE('Fibonacci Series up to ' || n || ':');
    DBMS_OUTPUT.PUT_LINE(a);
    DBMS_OUTPUT.PUT_LINE(b);
    FOR i IN 3..n LOOP
      c := a + b;
      DBMS_OUTPUT.PUT_LINE(c);
      a := b;
      b := c;
    END LOOP;
  END generate_fib;
END fib_pkg;
/

-- Execute
EXEC fib_pkg.generate_fib(10);
```

### Q10. How to provide auto increment using Sequence?

**Answer:**
```sql
-- Create sequence
CREATE SEQUENCE emp_seq
  START WITH 1000
  INCREMENT BY 1
  NOCACHE
  NOCYCLE;

-- Use in table
INSERT INTO employees VALUES (emp_seq.NEXTVAL, 'John', 50000);

-- Get current value
SELECT emp_seq.CURRVAL FROM dual;
```

---

## True/False Quick Reference

| Statement | Answer |
|-----------|--------|
| FOR EACH ROW used in row trigger | ✅ True |
| Default mode in Procedure is IN | ✅ True |
| %ISFOUND checks rows fetched | ✅ True |
| Exception is compile-time error | ❌ False (runtime) |
| System events: LOGON, LOGOFF, etc. | ✅ True |

---

*For detailed answers, see Unit2_SQL_Plus_PL_SQL.md*