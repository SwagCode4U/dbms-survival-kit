# Unit 3: IMPORT/EXPORT & SQL*Loader

## Overview

This unit covers data movement utilities in Oracle - EXPORT, IMPORT, and SQL*Loader.

## Topics Covered

- EXPORT Utility & Modes
- IMPORT Utility & Options
- SHOW & INDEXFILE Options
- SQL*Loader Components
- Control File Structure
- Conventional vs Direct Path Loading
- Error Handling

## Key Concepts

### EXPORT Modes

| Mode | Command | Description |
|------|---------|-------------|
| Full | `FULL=Y` | Entire database |
| User | `OWNER=user` | Schema level |
| Table | `TABLES=emp` | Specific tables |

### EXPORT Command Examples

```bash
# Full export
exp system/manager FULL=Y FILE=full.dmp

# User export
exp scott/tiger OWNER=scott FILE=scott.dmp

# Table export
exp scott/tiger TABLES=emp,dept FILE=tables.dmp

# With parameters
exp scott/tiger TABLES=emp GRANTS=Y INDEXES=Y ROWS=Y
```

### IMPORT Command Examples

```bash
# Full import
imp system/manager FULL=Y FILE=full.dmp

# Preview (no actual import)
imp user/pass FILE=file.dmp SHOW=Y

# Ignore errors
imp user/pass FILE=file.dmp IGNORE=Y

# Generate index file
imp user/pass FILE=file.dmp INDEXFILE=indexes.sql
```

### SQL*Loader Control File

```sql
LOAD DATA
INFILE 'data.txt'
BADFILE 'data.bad'
DISCARDFILE 'data.dsc'
INTO TABLE employees
FIELDS TERMINATED BY ','
(
  emp_id,
  emp_name,
  salary,
  hire_date "TO_DATE(:hire_date,'YYYY-MM-DD')"
)
```

### Conventional vs Direct Path

| Feature | Conventional | Direct Path |
|---------|-------------|-------------|
| Speed | Slower | 10-50x faster |
| Triggers | Fires | Skips |
| Constraints | Checks | Minimal |
| redo logging | Full | Minimal |

---

## Quick Reference

```bash
# Run SQL*Loader
sqlldr scott/tiger control=load.ctl

# Direct path
sqlldr scott/tiger control=load.ctl DIRECT=TRUE

# With log
sqlldr scott/tiger control=load.ctl LOG=load.log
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