# 🎯 UNIT 2: SQL Plus for Administrators & PL/SQL
## Question Bank with Hinglish Explanations | 17 Marks

---

## ═══════════════════════════════════════
## PART A: MULTIPLE CHOICE QUESTIONS (MCQs)
## ═══════════════════════════════════════

### Q1. What is SQL*Plus primarily used for?
- A) Database backup
- B) Interactive query tool ✅
- C) Creating reports only
- D) Network configuration

> **Explanation / Samjho:**
> SQL*Plus ek interactive command-line tool hai jo Oracle ke saath query execute karne ke liye use hota hai. Aap SQL commands likh sakte ho aur results dek sakte ho.
> // Real life: Calculator jaisa - aap commands doge, result aayega

---

### Q2. Which command is used to execute SQL script file in SQL*Plus?
- A) RUN
- B) EXECUTE
- C) @ ✅
- D) START

> **Explanation / Samjho:**
> @ symbol use hota hai script file execute karne ke liye. For example: @script.sql ya @@schema.sql
> // .sql file mein likhe commands run karne ke liye

---

### Q3. What is the purpose of SPOOL command in SQL*Plus?
- A) Connect to database
- B) Save output to file ✅
- C) Format reports
- D) Delete records

> **Explanation / Samjho:**
> SPOOL output ko file mein save karne ke liye use hota hai.
> ```sql
> SPOOL result.txt
> SELECT * FROM employees;
> SPOOL OFF  -- File save hogi
> ```

---

### Q4. Which SQL*Plus command shows table structure?
- A) VIEW TABLE
- B) LIST TABLE
- C) DESCRIBE ✅
- D) STRUCTURE TABLE

> **Explanation / Samjho:**
> DESCRIBE ya DESC table ka structure dikhata hai - columns, data types, null/not null.
> ```sql
> DESC employees;
> -- Output:
> -- Name          Null?     Type
> -- ------------- -------- ------------
> -- EMP_ID        NOT NULL NUMBER(4)
> -- EMP_NAME               VARCHAR2(50)
> ```

---

### Q5. What does SET ECHO OFF do?
- A) Turns off display
- B) Hides command showing ✅
- C) Stops error messages
- D) Disables connect

> **Explanation / Samjho:**
> SET ECHO OFF command ko hide karta hai output se. Sirf results dikhenge, commands nahi.
> // Clean output ke liye useful

---

### Q6. What is a CURSOR in PL/SQL?
- A) A type of variable
- B) A pointer to result set ✅
- C) A loop counter
- D) An exception handler

> **Explanation / Samjho:**
> Cursor ek memory structure hai jo SELECT statement ke results hold karta hai. Isse aap row-by-row process kar sakte ho.
> // Like: Room ka darwaza jo multiple rows ke liye open rehta hai

---

### Q7. Which is NOT a PL/SQL composite data type?
- A) RECORD
- B) VARRAY
- C) TABLE
- D) CURSOR ✅

> **Explanation / Samjho:**
> - **RECORD**: Multiple fields (like struct in C)
> - **VARRAY**: Fixed-size array
> - **TABLE**: Dynamic array (nested table)
> - CURSOR ek pointer hai, data type nahi

---

### Q8. What is the correct syntax for explicit cursor?
- A) CURSOR emp_cur IS SELECT * FROM employees;
- B) CURSOR emp_cur IS SELECT * FROM employees WHERE dept_id=10; ✅
- C) CREATE CURSOR emp_cur FOR employees;
- D) DECLARE emp_cur CURSOR FOR employees;

> **Explanation / Samjho:**
> Explicit cursor declare karne ka sahi tarika:
> ```sql
> CURSOR cursor_name IS select_statement;
> ```

---

### Q9. What is a TRIGGER in Oracle?
- A) A scheduled job
- B) Event-driven program ✅
- C) A backup process
- D) A user account

> **Explanation / Samjho:**
> Trigger ek special program hai jo automatically execute hota hai jab koi event occur hota hai (INSERT, UPDATE, DELETE).
> // Real life: Security camera - koi aata hai toh recording start ho jata hai

---

### Q10. Which trigger fires BEFORE INSERT?
- A) AFTER INSERT
- B) BEFORE INSERT ✅
- C) INSTEAD OF INSERT
- D) FOR INSERT

> **Explanation / Samjho:**
> - **BEFORE INSERT**: Pehle chalata hai, phir insert hota hai
> - **AFTER INSERT**: Insert hone ke baad chalata hai
> - **INSTEAD OF**: DML operation ko replace karta hai (for views)

---

## ═══════════════════════════════════════
## PART B: SHORT ANSWER QUESTIONS (2-3 Marks)
## ═══════════════════════════════════════

### Q11. Explain SQL*Plus COPY Command with example.

**Answer:**

**SQL*Plus COPY Command:**
Data ek database se doosre database mein copy karne ke liye use hota hai.

**Syntax:**
```sql
COPY FROM source_db USER/PASS@connect_string -
     TO dest_db USER/PASS@connect_string -
     APPEND|CREATE|REPLACE|INSERT table_name -
     USING select_statement
```

**Example 1: Create new table**
```sql
COPY FROM scott/tiger@ORCL -
     TO guest/change@ORCL2 -
     CREATE emp_backup -
     USING SELECT * FROM employees WHERE dept_id=10;
```

**Example 2: Append to existing table**
```sql
COPY FROM scott/tiger@ORCL -
     TO guest/change@ORCL2 -
     APPEND emp_backup -
     USING SELECT * FROM employees WHERE dept_id=20;
```

**Options:**
- **CREATE**: Naya table banata hai (fail if exists)
- **REPLACE**: Purana table drop karke naya banata hai
- **APPEND**: Data add karta hai existing mein
- **INSERT**: Insert karta hai (table exist karna chahiye)

> **Hinglish Tip**: COPY = "Ek jagah se doosri jagah data bhejna"

---

### Q12. Explain how to trace SQL statements in SQL*Plus.

**Answer:**

**Method 1: AUTOTRACE**
```sql
-- Enable autotrace
SET AUTOTRACE ON
-- OR with statistics
SET AUTOTRACE TRACEONLY

-- Run query
SELECT e.emp_name, d.dept_name
FROM employees e, departments d
WHERE e.dept_id = d.dept_id;

-- Output shows:
-- Execution Plan
-- Statistics (buffers, reads, etc.)
```

**Method 2: EXPLAIN PLAN**
```sql
-- Explain the query
EXPLAIN PLAN FOR
SELECT * FROM employees WHERE emp_id = 100;

-- View the plan
SELECT * FROM TABLE(dbms_xplan.display);
```

**Method 3: SET TIMING ON**
```sql
SET TIMING ON
SELECT * FROM large_table; -- Shows execution time
```

**Method 4: SET LINESIZE & PAGESIZE**
```sql
SET LINESIZE 200
SET PAGESIZE 50
```

---

### Q13. What is Oracle Enterprise Manager? Explain its architecture.

**Answer:**

**Oracle Enterprise Manager (OEM):**
Ek web-based GUI tool hai jo Oracle database manage karne ke liye use hota hai.

**Components:**

| Component | Description |
|-----------|------------|
| Oracle Management Service (OMS) | Central server |
| Oracle Management Agent | On each managed host |
| Oracle Management Repository | Stores data in repository DB |
| Web Browser | Access via HTTP/HTTPS |

**How it works:**
```
┌─────────────────────────────────────────────────┐
│              Browser (Client)                    │
│        https://oms_host:1159/em                  │
└────────────────────┬────────────────────────────┘
                     │ HTTP/HTTPS
                     ↓
┌─────────────────────────────────────────────────┐
│      Oracle Management Service (OMS)              │
│    • Central administration console            │
│    • Job scheduling                            │
│    • Alert management                        │
└─────────────────��──┬────────────────────────────┘
                     │
        ┌─────────────┴─────────────┐
        ↓                           ↓
┌──────────────────┐    ┌──────────────────┐
│  Management      │    │  Management       │
│  Agent (Host 1)  │    │  Agent (Host 2)   │
│  • Collects data  │    │  • Collects data   │
│  • Executes jobs │    │  • Executes jobs   │
└────────┬─────────┘    └────────┬─────────┘
         ↓                        ↓
┌──────────────────┐    ┌──────────────────┐
│   Database 1     │    │   Database 2      │
└──────────────────┘    └──────────────────┘
```

**Features:**
1. **Performance Monitoring**: Real-time metrics
2. **Backup & Recovery**: RMAN integration
3. **User Management**: Create/drop users
4. **Space Management**: Tablespace monitoring
5. **SQL Tuning**: Automatic SQL tuning
6. **Patching**: Apply patches

---

### Q14. Explain the different types of Cursors.

**Answer:**

**1. Implicit Cursor:**
- SQL statement jo koi naam nahi dete
- Automatically create hota hai for DML statements
- FOR loop mein bhi implicit cursor hota hai

```sql
-- Implicit cursor example
BEGIN
  FOR emp_rec IN (SELECT * FROM employees)
  LOOP
    DBMS_OUTPUT.PUT_LINE(emp_rec.emp_name);
  END LOOP;
END;
```

**2. Explicit Cursor:**
- Hum declare karte hain naam ke saath
- Manual control milta hai
- OPEN, FETCH, CLOSE commands use hote hain

```sql
DECLARE
  CURSOR emp_cursor IS
    SELECT emp_name, salary FROM employees
    WHERE dept_id = 10;
  emp_rec emp_cursor%ROWTYPE;
BEGIN
  OPEN emp_cursor;
  FETCH emp_cursor INTO emp_rec;
  DBMS_OUTPUT.PUT_LINE(emp_rec.emp_name);
  CLOSE emp_cursor;
END;
```

**Cursor Attributes:**

| Attribute | Description |
|-----------|-------------|
| %FOUND | Rows found? (TRUE/FALSE) |
| %NOTFOUND | No rows? (TRUE/FALSE) |
| %ISOPEN | Cursor open? |
| %ROWCOUNT | Rows processed |

```sql
-- Using cursor attributes
IF emp_cursor%FOUND THEN
  DBMS_OUTPUT.PUT_LINE('Records found');
END IF;
```

---

### Q15. Explain Exception Handling in PL/SQL.

**Answer:**

**Exception = Error condition jo program execution rok deta hai.**

**Types of Exceptions:**

1. **Predefined Exceptions** (Oracle-provided):
```sql
-- Examples:
NO_DATA_FOUND    -- SELECT returned no rows
TOO_MANY_ROWS   -- More than one row returned
Dup_Val_On_Index-- Duplicate value in unique index
Invalid_Number  -- Invalid number conversion
Value_Error    -- Arithmetic/size error
Zero_Divide     -- Division by zero
```

2. **User-Defined Exceptions**:
```sql
DECLARE
  e_salary_low EXCEPTION;
BEGIN
  IF :new.salary < 5000 THEN
    RAISE e_salary_low;
  END IF;
EXCEPTION
  WHEN e_salary_low THEN
    DBMS_OUTPUT.PUT_LINE('Salary too low!');
END;
```

**Exception Handling:**

```sql
DECLARE
  v_empno employees.emp_id%TYPE := &empno;
  v_name employees.emp_name%TYPE;
BEGIN
  SELECT emp_name INTO v_name
  FROM employees
  WHERE emp_id = v_empno;
  DBMS_OUTPUT.PUT_LINE('Employee: ' || v_name);
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    DBMS_OUTPUT.PUT_LINE('Employee not found!');
  WHEN TOO_MANY_ROWS THEN
    DBMS_OUTPUT.PUT_LINE('Multiple employees found!');
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
```

**SQLERRM Function:**
Error message return karta hai.

> **Hinglish Tip**: Exception = "Error jo aap handle kar sakte ho"

---

## ���══════════════════════════════════════
## PART C: PL/SQL OBJECTS (Long Answers)
## ═══════════════════════════════════════

### Q16. Explain Index, View, Sequence, and Trigger with examples.

**Answer:**

**1. INDEX:**

```sql
-- Create index
CREATE INDEX idx_emp_name ON employees(emp_name);

-- Unique index
CREATE UNIQUE INDEX idx_emp_id ON employees(emp_id);

-- Composite index
CREATE INDEX idx_dept_emp ON employees(dept_id, emp_name);

-- Drop index
DROP INDEX idx_emp_name;
```

> **When to create**: WHERE clause mein column use hota hai, ya joins mein

---

**2. VIEW:**

```sql
-- Simple view
CREATE VIEW v_emp_dept AS
SELECT e.emp_id, e.emp_name, d.dept_name
FROM employees e, departments d
WHERE e.dept_id = d.dept_id;

-- Query via view
SELECT * FROM v_emp_dept;

-- Complex view (with functions)
CREATE VIEW v_emp_salary AS
SELECT emp_id, emp_name, salary,
  CASE
    WHEN salary > 50000 THEN 'HIGH'
    WHEN salary > 30000 THEN 'MEDIUM'
    ELSE 'LOW'
  END AS salary_grade
FROM employees;

-- Update via view (only simple views)
INSERT INTO v_emp_dept VALUES (101, 'John', 'IT');
```

> **Hinglish Tip**: View = "Shop window" - dikhata hai, original data alag rehta hai

---

**3. SEQUENCE:**

```sql
-- Create sequence
CREATE SEQUENCE seq_emp_id
  START WITH 1000
  INCREMENT BY 1
  MAXVALUE 999999
  NOCACHE
  NOCYCLE;

-- Use sequence
INSERT INTO employees VALUES (seq_emp_id.NEXTVAL, 'ABC', 100);

-- Get current value
SELECT seq_emp_id.CURRVAL FROM dual;

-- Alter sequence
ALTER SEQUENCE seq_emp_id INCREMENT BY 2;

-- Drop sequence
DROP SEQUENCE seq_emp_id;
```

> **Use**: Auto-increment ke liye (like Primary Key)

---

**4. TRIGGER:**

```sql
-- Basic trigger
CREATE OR REPLACE TRIGGER trg_emp_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
  :NEW.hire_date := SYSDATE;
  :NEW.created_by := USER;
END;
/

-- Trigger with condition
CREATE OR REPLACE TRIGGER trg_check_salary
BEFORE INSERT OR UPDATE OF salary ON employees
FOR EACH ROW
WHEN (NEW.salary < 5000)
BEGIN
  RAISE_APPLICATION_ERROR(-20001, 'Salary must be >= 5000');
END;
/

-- AFTER trigger
CREATE OR REPLACE TRIGGER trg_audit_emp
AFTER INSERT OR DELETE ON employees
FOR EACH ROW
BEGIN
  IF INSERTING THEN
    INSERT INTO audit_log VALUES (SYSDATE, 'INSERT', :NEW.emp_id);
  ELSE
    INSERT INTO audit_log VALUES (SYSDATE, 'DELETE', :OLD.emp_id);
  END IF;
END;
/
```

---

### Q17. Explain Procedure, Function, and Package with examples.

**Answer:**

**1. PROCEDURE:**

```sql
-- Create procedure
CREATE OR REPLACE PROCEDURE add_employee(
  p_name IN employees.emp_name%TYPE,
  p_dept IN employees.dept_id%TYPE,
  p_salary IN employees.salary%TYPE
)
AS
BEGIN
  INSERT INTO employees (emp_id, emp_name, dept_id, salary, hire_date)
  VALUES (seq_emp_id.NEXTVAL, p_name, p_dept, p_salary, SYSDATE);
  COMMIT;
  DBMS_OUTPUT.PUT_LINE('Employee added successfully!');
END;
/

-- Execute procedure
EXEC add_employee('Rahul', 10, 35000);
-- OR
BEGIN
  add_employee('Rahul', 10, 35000);
END;
```

---

**2. FUNCTION:**

```sql
-- Create function
CREATE OR REPLACE FUNCTION get_emp_count(p_dept_id NUMBER)
RETURN NUMBER
AS
  v_count NUMBER;
BEGIN
  SELECT COUNT(*) INTO v_count
  FROM employees
  WHERE dept_id = p_dept_id;
  RETURN v_count;
END;
/

-- Use function
SELECT get_emp_count(10) FROM dual;
-- OR in PL/SQL
DECLARE
  v_cnt NUMBER;
BEGIN
  v_cnt := get_emp_count(10);
  DBMS_OUTPUT.PUT_LINE('Count: ' || v_cnt);
END;
```

**Difference:**

| Feature | Procedure | Function |
|---------|-----------|----------|
| Return value | Optional (OUT param) | Must return (RETURN) |
| Use in SQL | No | Yes |
| Call method | EXEC/BEGIN | Like expression |
| DML support | Yes | No (in SQL) |

---

**3. PACKAGE:**

```sql
-- Package specification
CREATE OR REPLACE PACKAGE emp_pkg AS
  PROCEDURE add_employee(p_name VARCHAR2, p_salary NUMBER);
  PROCEDURE remove_employee(p_id NUMBER);
  FUNCTION get_salary(p_id NUMBER) RETURN NUMBER;
  v_version CONSTANT VARCHAR2(10) := '1.0';
END emp_pkg;
/

-- Package body
CREATE OR REPLACE PACKAGE BODY emp_pkg AS
  PROCEDURE add_employee(p_name VARCHAR2, p_salary NUMBER)
  AS
  BEGIN
    INSERT INTO employees VALUES (seq_emp_id.NEXTVAL, p_name, p_salary);
    COMMIT;
  END;
  
  PROCEDURE remove_employee(p_id NUMBER)
  AS
  BEGIN
    DELETE FROM employees WHERE emp_id = p_id;
    COMMIT;
  END;
  
  FUNCTION get_salary(p_id NUMBER) RETURN NUMBER
  AS
    v_sal NUMBER;
  BEGIN
    SELECT salary INTO v_sal FROM employees WHERE emp_id = p_id;
    RETURN v_sal;
  END;
END emp_pkg;
/

-- Use package
BEGIN
  emp_pkg.add_employee('ABC', 25000);
  DBMS_OUTPUT.PUT_LINE(emp_pkg.get_salary(100));
END;
```

> **Hinglish Tip**: Package = "Toolbox" - related procedures/functions ek saath

---

## ═══════════════════════════════════════
## PART D: DATABASE ADMINISTRATION TOOLS
## ═══════════════════════════════════════

### Q18. Explain various Database Administration tools in Oracle.

**Answer:**

**1. SQL*Plus:**
Command-line tool for SQL and PL/SQL.

```bash
# Connect
sqlplus / as sysdba
sqlplus scott/tiger

# Run script
@script.sql

# Execute PL/SQL
EXEC procedure_name
```

---

**2. Oracle Enterprise Manager (OEM):**
Web-based GUI management console.

```bash
# Access
http://hostname:1159/em
```

---

**3. Database Configuration Assistant (DBCA):**
GUI for creating/configuring databases.

```bash
# Launch
dbca
```

**Options:**
- Create Database
- Configure Database Options
- Delete Database
- Manage Templates

---

**4. Network Configuration Assistant (NETCA):**
Configure network/listener.

```bash
# Launch
netca
```

---

**5. Oracle SQL Developer:**
Free GUI tool.

```bash
# Connect
# Host: localhost
# Port: 1521
# SID: ORCL
```

---

### Q19. Explain how to use SQL to create SQL (Dynamic SQL).

**Answer:**

**Method 1: Execute Immediate (for DDL)**
```sql
-- Create table dynamically
DECLARE
  v_sql VARCHAR2(500);
BEGIN
  v_sql := 'CREATE TABLE test_' || TO_CHAR(SYSDATE, 'YYYYMMDD') || 
           ' (id NUMBER, name VARCHAR2(50))';
  EXECUTE IMMEDIATE v_sql;
  DBMS_OUTPUT.PUT_LINE('Table created');
END;
```

---

**Method 2: Using Bind Variables**
```sql
-- Insert with bind variables
DECLARE
  v_sql VARCHAR2(200);
BEGIN
  v_sql := 'INSERT INTO employees VALUES (:1, :2, :3)';
  EXECUTE IMMEDIATE v_sql USING 100, 'John', 50000;
  COMMIT;
END;
```

---

**Method 3: Using FORALL**
```sql
-- Bulk insert using FORALL
DECLARE
  TYPE t_ids IS TABLE OF NUMBER;
  TYPE t_names IS TABLE OF VARCHAR2(50);
  v_ids t_ids := t_ids(101, 102, 103);
  v_names t_names := t_names('A', 'B', 'C');
BEGIN
  FORALL i IN 1..v_ids.COUNT
    INSERT INTO temp_emp VALUES (v_ids(i), v_names(i));
  COMMIT;
END;
```

---

**Method 4: DBMS_OUTPUT for Dynamic Queries**
```sql
-- Generate CREATE statements
DECLARE
  v_sql VARCHAR2(200);
BEGIN
  FOR r IN (SELECT table_name FROM user_tables)
  LOOP
    v_sql := 'SELECT COUNT(*) FROM ' || r.table_name;
    DBMS_OUTPUT.PUT_LINE(r.table_name || ': ' || v_sql);
  END LOOP;
END;
```

> **Hinglish Tip**: Dynamic SQL = "Script jo runtime pe banta hai"

---

## ═══════════════════════════════════════
## QUICK REVISION SUMMARY
## ═══════════════════════════════════════

### Must Remember Points:

**SQL*Plus Commands:**
- @ = Run script
- SPOOL = Save output
- DESCRIBE = Show structure
- SET ECHO = Show/hide commands
- SET TIMING = Show execution time

**PL/SQL Types:**
- Implicit Cursor = Automatic
- Explicit Cursor = Manual control
- %FOUND, %NOTFOUND, %ROWCOUNT, %ISOPEN = Attributes

**PL/SQL Objects:**
- **Procedure**: Task perform, no return
- **Function**: Calculate, return value
- **Trigger**: Event-based automatic
- **Package**: Group related objects

**Exception Handling:**
- NO_DATA_FOUND = No rows
- TOO_MANY_ROWS = Multiple rows
- OTHERS = All exceptions

**Backup Tools:**
- COPY = Copy data between databases
- Enterprise Manager = Web console

---

## PRACTICAL EXAMPLES

### Example 1: Complete PL/SQL Block
```sql
DECLARE
  CURSOR emp_cur(p_dept NUMBER) IS
    SELECT emp_id, emp_name, salary
    FROM employees
    WHERE dept_id = p_dept;
  v_total NUMBER := 0;
BEGIN
  FOR rec IN emp_cur(10)
  LOOP
    DBMS_OUTPUT.PUT_LINE(rec.emp_name || ' - ' || rec.salary);
    v_total := v_total + rec.salary;
  END LOOP;
  DBMS_OUTPUT.PUT_LINE('Total: ' || v_total);
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

---

### Example 2: Create Audit Trigger
```sql
CREATE OR REPLACE TRIGGER trg_audit
AFTER INSERT OR UPDATE OR DELETE ON employees
FOR EACH ROW
DECLARE
  v_op VARCHAR2(10);
BEGIN
  IF INSERTING THEN
    v_op := 'INSERT';
  ELSIF UPDATING THEN
    v_op := 'UPDATE';
  ELSE
    v_op := 'DELETE';
  END IF;
  
  INSERT INTO audit_log (op_date, operation, old_id, new_id)
  VALUES (SYSDATE, v_op, :OLD.emp_id, :NEW.emp_id);
END;
/
```

---

**END OF UNIT 2 QUESTION BANK**
**17 Marks | All Topics Covered**

---

*📌 Focus Areas: SQL*Plus commands (2 marks), PL/SQL basics (2-3 marks), Cursors (2-3 marks), Exception handling (2 marks), Triggers (3 marks), Procedures/Functions (3 marks)*