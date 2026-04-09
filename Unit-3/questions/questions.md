# Unit 3: Practice Questions - IMPORT/EXPORT & SQL*Loader

---

## 📋 EXAM 2024 & 2025 - One Mark Questions

### April 2024 (Direct Answers):
1. **BACKUP** → Copy of database files for recovery
2. **Direct loading doesn't check constraints** → Direct path
3. **Discard file is used as input in SQL*Loader** → False (output)
4. **Purpose of LOAD parameter** → Number of records to load
5. **Rollback segment circular** → Yes
6. **Input of SQL*Loader** → Control file + Data file
7. **What is logical data?** → User view of data (independent of physical storage)
8. **Fragmented Tablespace** → Free space scattered, needs coalescing

### April 2025 (Direct Answers):
1. **What is SQL*Loader?** → Utility to load data from external files to Oracle
2. **What is PCTINCREASE?** → Percentage growth for tablespace autoextend
3. **Rollback segment circular fashion** → Yes
4. **List two compulsory parameters in SQLLDR** → control file, data file
5. **What is logical data?** → Data as users perceive it
6. **Performance tuning - lower time is better** → True
7. **Control file is input in SQL*Loader** → True

---

## Multiple Choice Questions

### Q1. What is the Oracle EXPORT utility used for?
- A) Import data from other databases
- B) Export data from Oracle to files ✅
- C) Backup control files
- D) Create tables

### Q2. Which file format does Oracle EXPORT create?
- A) .txt
- B) .csv
- C) .dmp ✅
- D) .xls

### Q3. What is the full export mode that exports entire database?
- A) TABLE
- B) USER
- C) FULL ✅
- D) SCHEMA

### Q4. Which SQL*Loader method loads data directly into database buffers?
- A) Conventional path
- B) Direct path ✅
- C) Parallel path
- D) Bulk path

### Q5. What is the purpose of INDEXFILE in Import/Export?
- A) To export indexes only
- B) To generate CREATE statements ✅
- C) To skip indexes during import
- D) To rebuild indexes

---

## Short Answer Questions

### Q6. Define Latches (Exam 2025 - 5 marks)

**Answer:**
- Light-weight, low-level memory locks
- Protect shared memory structures (SGA) in Oracle
- Acquired automatically by Oracle (not OS)
- Very fast, short duration
- Used for: Buffer cache, Shared pool, Redo allocation

**Types:**
- **Willing to Wait**: Default, retries if busy
- **Nowait**: Returns immediately if busy

```sql
-- Check latches
SELECT name, gets, misses FROM v$latch WHERE misses > 0;
```

### Q7. Explain IMP command with different parameters (Exam 2024 & 2025 - 5 marks)

**Answer:**

```bash
# Basic import
imp user/pass FILE=exp.dmp

# Full import
imp system/manager FULL=Y FILE=full.dmp

# Import specific tables
imp user/pass TABLES=emp FILE=tables.dmp

# Preview (SHOW only)
imp user/pass FILE=file.dmp SHOW=Y

# Ignore errors (continue on errors)
imp user/pass FILE=file.dmp IGNORE=Y

# Generate index file
imp user/pass FILE=file.dmp INDEXFILE=indexes.sql

# Import with remap
imp system/manager FILE=exp.dmp FROMUSER=scott TOUSER=hr
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| FILE | Export file name |
| FULL | Import entire database |
| TABLES | Specific tables |
| SHOW | Preview only |
| IGNORE | Ignore errors |
| INDEXFILE | Generate DDL |
| FROMUSER/TOUSER | Schema mapping |

### Q8. Explain Direct vs Conventional path loading (Exam 2024 & 2025 - 5 marks)

**Answer:**

| Feature | Conventional | Direct Path |
|---------|-------------|-------------|
| Method | SQL INSERT | Direct load |
| Speed | Slower | 10-50x faster |
| Triggers | Fires | Skips |
| Constraints | Checks | Minimal |
| redo logging | Full | Minimal |
| Indexes | Maintained | Rebuild needed |

**Why Direct path is faster:**
1. Bypasses SQL layer
2. Writes directly to datafiles
3. Minimal redo logging
4. Array inserts

```bash
# Conventional
sqlldr user/pass control=load.ctl

# Direct path
sqlldr user/pass control=load.ctl DIRECT=TRUE
```

### Q9. Explain loading scheme where data file resides in control file (Exam 2024 - 5 marks)

**Answer:**
- Inline data in control file using `INFILE *` and `BEGINDATA`

```sql
LOAD DATA
INFILE *  -- Data inline in control file
INTO TABLE employees
FIELDS TERMINATED BY ','
(emp_id, emp_name, salary)
BEGINDATA
100,John,50000
101,Alice,60000
102,Bob,55000
```

---

## True/False Quick Reference

| Statement | Answer |
|-----------|--------|
| Direct path doesn't check constraints | ✅ True |
| Discard file is input in SQL*Loader | ❌ False |
| Rollback segment circular | ✅ True |
| Control file is input in SQL*Loader | ✅ True |
| Lower time is better in tuning | ✅ True |
| Logical data independent of physical | ✅ True |

---

## SQL*Loader Control File Example

```sql
LOAD DATA
INFILE 'data.txt'
BADFILE 'data.bad'
DISCARDFILE 'data.dsc'
INTO TABLE employees
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
(
  emp_id,
  emp_name,
  hire_date "TO_DATE(:hire_date,'YYYY-MM-DD')",
  salary
)
```

---

*For detailed answers, see Unit3_Import_Export_SQLLoader.md*