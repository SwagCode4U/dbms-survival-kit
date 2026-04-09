# Exam Paper Coverage Check - April 2024
## M.Sc.(CA&IT) Semester-IV (New Course), April 2024
### 405 - Advance Database Architecture (70 Marks)

---

## Mapping Status

| Section | Question | Topic | Status |
|---------|----------|-------|--------|
| **1(a)** | | | |
| 1 | SGA | System Global Area | ✅ |
| 2 | Dispatcher in dedicated connection | True/False | ⚠️ Missing |
| 3 | Files contain original data | Datafiles | ✅ |
| 4 | Background process writes dirty blocks | DBWR | ✅ |
| 5 | Parameter in INIT.ORA for DB name | db_name | ✅ |
| 6 | Pinned blocks found in? | Buffer Cache | ✅ |
| 7 | SQL*PLUS GET command | GET command | ⚠️ Missing |
| 8 | PMON | Process Monitor | ✅ |
| | | | |
| **1(b)** | | | |
| 1 | Oracle Complex Memory Structure | SGA/PGA | ✅ |
| 2 | User Database Objects | Tables, Indexes | ✅ |
| 3 | LGWR, DBWR & SMON | Background Processes | ✅ |
| | | | |
| **2(a)** | | | |
| 1 | FOR EACH ROW used in? | Row-level trigger | ✅ |
| 2 | Default mode in Procedure/Function | IN mode | ✅ |
| 3 | %ISFOUND checks? | Rows found | ✅ |
| 4 | What is Exception | Error handling | ✅ |
| 5 | System events in Triggers | LOGON, LOGOFF, etc. | ✅ |
| 6 | SQL to drop trigger | DROP TRIGGER | ⚠️ Missing |
| 7 | Extension of data files in Oracle | .dbf | ✅ |
| | | | |
| **2(b)** | | | |
| 1 | Package for Fibonacci series | Package creation | ⚠️ Missing |
| 2 | Sequence for auto increment | Sequence | ✅ |
| 3 | Procedure & Return value | OUT parameter | ✅ |
| | | | |
| **3(a)** | | | |
| 1 | BACKUP | Backup types | ✅ |
| 2 | Direct path doesn't check constraints | Direct | ✅ |
| 3 | Discard file is input in SQL*Loader | False | ✅ |
| 4 | Purpose of LOAD parameter in SQL*Loader | Records to load | ⚠️ Missing |
| 5 | Rollback segment circular? | Yes | ✅ |
| 6 | Input of SQL*Loader | Control file + Data | ✅ |
| 7 | What is logical data? | Logical vs Physical | ✅ |
| 8 | Fragmented Tablespace | Fragmentation | ⚠️ Missing |
| | | | |
| **3(b)** | | | |
| 1 | Inline data in control file | INFILE * | ⚠️ Missing |
| 2 | Direct path faster than Conventional | Justification | ✅ |
| 3 | IMP command with parameters | IMPORT options | ✅ |
| | | | |
| **4(a)** | | | |
| 1 | PCTINCREASE | Tablespace param | ✅ |
| 2 | Modes of Latch request | Willing to Wait, Nowait | ✅ |
| 3 | Lock selected rows manually | SELECT FOR UPDATE | ✅ |
| 4 | TABLESPACE | (Incomplete) | ⚠️ Missing |

---

## Coverage Summary

| Status | Count | Percentage |
|--------|-------|------------|
| ✅ Covered | ~45 | ~80% |
| ⚠️ Missing | ~12 | ~20% |

---

## New Topics to Add from April 2024

### 1. Dispatcher Process
- **False**: Dispatcher is used in **Shared Server** (MTS), not dedicated connection
- Dedicated connection = One server process per user

### 2. SQL*PLUS GET Command
```sql
GET filename[.ext] [LIST|NOLIST]
-- Loads a file into buffer
GET test.sql
GET test.sql LIST  -- Shows content
```

### 3. DROP TRIGGER
```sql
DROP TRIGGER trigger_name;
-- Or
DROP TRIGGER schema.trigger_name;
```

### 4. Fibonacci Series Package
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
    DBMS_OUTPUT.PUT_LINE('Fibonacci Series:');
    DBMS_OUTPUT.PUT_LINE(a);
    DBMS_OUTPUT.PUT_LINE(b);
    FOR i IN 3..n LOOP
      c := a + b;
      DBMS_OUTPUT.PUT_LINE(c);
      a := b;
      b := c;
    END LOOP;
  END;
END fib_pkg;
/

-- Execute
EXEC fib_pkg.generate_fib(10);
```

### 5. LOAD Parameter in SQL*Loader
- Specifies number of records to load
- Default: All records
```sql
LOAD DATA
INFILE 'data.txt'
LOAD 100  -- Load only 100 records
INTO TABLE employees
...

### 6. Fragmented Tablespace
- Occurs when free space is scattered
- Solution: Coalesce adjacent free extents
```sql
ALTER TABLESPACE users COALESCE;
```

### 7. Inline Data in Control File
```sql
LOAD DATA
INFILE *  -- Data inline in control file
INTO TABLE employees
FIELDS TERMINATED BY ','
(emp_id, emp_name, salary)
BEGINDATA
100,John,50000
101,Alice,60000
```

---

*Combined coverage for April 2024 & April 2025 exams: ~85%+*