# Unit 2: SQL Plus for Administrators & PL/SQL

## Overview

This unit covers SQL*Plus administration, PL/SQL basics, and advanced programming concepts.

## Topics Covered

- SQL*Plus Administration Commands
- COPY Command & Tracing
- Oracle Enterprise Manager (OEM)
- PL/SQL Basics
- Cursors (Implicit & Explicit)
- Exception Handling
- Index, View, Sequence
- Triggers
- Procedures, Functions, Packages

## Key Concepts

### SQL*Plus Commands

```sql
@filename       -- Run script file
SPOOL file.txt  -- Save output to file
DESC table      -- Show table structure
SET ECHO OFF    -- Hide commands
SET TIMING ON   -- Show execution time
```

### PL/SQL Cursors

**Implicit Cursor**: Automatic (for loops, DML)
**Explicit Cursor**: Manual control (DECLARE, OPEN, FETCH, CLOSE)

### Cursor Attributes

| Attribute | Description |
|-----------|-------------|
| %FOUND | Rows found? |
| %NOTFOUND | No rows? |
| %ROWCOUNT | Rows processed |
| %ISOPEN | Cursor open? |

### Triggers

```sql
CREATE OR REPLACE TRIGGER trg_name
[BEFORE|AFTER] [INSERT|UPDATE|DELETE] ON table
FOR EACH ROW
BEGIN
  -- code
END;
/
```

### Procedure vs Function

| Procedure | Function |
|-----------|----------|
| Optional RETURN | Must RETURN |
| EXEC to call | Use in SELECT |
| Can do DML | Cannot in SQL |

---

## Quick Reference

```sql
-- Create sequence
CREATE SEQUENCE seq_name START WITH 1 INCREMENT BY 1;

-- Create view
CREATE VIEW view_name AS SELECT * FROM table WHERE condition;

-- Create trigger
CREATE TRIGGER trg BEFORE INSERT ON table FOR EACH ROW
BEGIN :NEW.col := value; END;

-- Create procedure
CREATE PROCEDURE proc_name AS BEGIN ... END;

-- Create function
CREATE FUNCTION func_name RETURN NUMBER AS BEGIN ... END;

-- Exception handling
EXCEPTION
  WHEN NO_DATA_FOUND THEN ...
  WHEN TOO_MANY_ROWS THEN ...
  WHEN OTHERS THEN ...
```

---

## Practice Questions

See `questions/questions.md` for detailed practice questions.

---

## 🔗 External Resources

📚 **[DBMS Survival Kit - Complete Guide](https://github.com/SwagCode4U/dbms-survival-kit)**

---

## Credits

**Made with ❤️ by [@mit](https://github.com/SwagCode4U)**