# 🎯 UNIT 3: IMPORT/EXPORT & SQL*Loader
## Question Bank with Hinglish Explanations | 18 Marks

---

## ═══════════════════════════════════════
## PART A: MULTIPLE CHOICE QUESTIONS (MCQs)
## ═══════════════════════════════════════

### Q1. What is the Oracle EXPORT utility used for?
- A) Import data from other databases
- B) Export data from Oracle to files ✅
- C) Backup control files
- D) Create tables

> **Explanation / Samjho:**
> EXPORT utility Oracle database se data ko extract karke files mein save karta hai (.dmp files). Ye backup ke liye ya data transfer ke liye use hota hai.
> // Real life: Room se items nikal ke boxes mein pack karna

---

### Q2. Which file format does Oracle EXPORT create?
- A) .txt
- B) .csv
- C) .dmp ✅
- D) .xls

> **Explanation / Samjho:**
> Oracle EXPORT creates binary .dmp files jo proprietary format hota hai. Sirf IMPORT isse read kar sakta hai.
> // Proprietary = Oracle-specific format

---

### Q3. What is the full export mode that exports entire database?
- A) TABLE
- B) USER
- C) FULL ✅
- D) SCHEMA

> **Explanation / Samjho:**
> Full export mode (FULL=Y) poore database ko export karta hai - saare users, tables, aur objects.
> ```
> exp system/manager FULL=Y FILE=full.dmp
> ```

---

### Q4. Which SQL*Loader method loads data directly into database buffers?
- A) Conventional path
- B) Direct path ✅
- C) Parallel path
- D) Bulk path

> **Explanation / Samjho:**
> Direct Path Loading database buffer cache ko skip karke seed directly datafiles mein write karta hai. Ye faster hai but some restrictions hain.
> // Conventional = Normal SQL INSERT style
> // Direct = Bypasses SQL processing layer

---

### Q5. What is the purpose of INDEXFILE in Import/Export?
- A) To export indexes only
- B) To generate CREATE statements ✅
- C) To skip indexes during import
- D) To rebuild indexes

> **Explanation / Samjho:**
> INDEXFILE parameter DDL statements generate karta hai jo import ke baad indexes create karne ke liye use kar sakte ho.
> ```
> imp file=exp.dmp INDEXFILE=create_indexes.sql
> ```

---

### Q6. Which is NOT a valid export parameter?
- A) TABLES
- B) ROWS
- C) COLUMNS ✅
- D) GRANTS

> **Explanation / Samjho:**
> Valid export parameters: TABLES, ROWS, GRANTS, INDEXES, CONSTRAINTS, TRIGGERS, etc.
> COLUMNS is not a valid parameter for exp utility.

---

### Q7. What does SHOW parameter do in IMP utility?
- A) Shows import progress
- B) Show what would be imported ✅
- C) Display error messages
- D) List exported files

> **Explanation / Samjho:**
> SHOW=yes sirf display karta hai ki kya import hoga, actual import nahi karta. Ye dry-run ke liye useful hai.
> ```
> imp file=test.dmp SHOW=Y
> ```

---

### Q8. Which SQL*Loader clause is used to skip header records?
- A) SKIP
- B) LOAD
- C) OPTIONS with SKIP= ✅
- D) HEADER

> **Explanation / Samjho:**
> OPTIONS (SKIP=n) header lines ko skip karne ke liye use hota hai.
> ```
> LOAD DATA
> OPTIONS (SKIP=1)
> INTO TABLE employees
> ```

---

### Q9. What is the control file in SQL*Loader?
- A) Database control file
- B) Defines how to load data ✅
- C) Log file configuration
- D) Error log file

> **Explanation / Samjho:**
> Control file (.ctl) defines:
> - Table name
> - Data file location
> - Field delimiters
> - Data types
> - Column mapping
> // Control file = "Instruction manual" for loading

---

### Q10. What is CONSTRAINS parameter in EXPORT?
- A) Exports only constraints
- B) Controls export behavior ✅
- C) Skips constraints
- D) Verifies constraints

> **Explanation / Samjho:**
> CONSTRAINS=Y (default) ensures that constraints bhi export honge. CONSTRAINS=N se constraints skip honge.
> ```
> exp system/manager FILE=exp.dmp CONSTRAINS=Y
> ```

---

## ═══════════════════════════════════════
## PART B: SHORT ANSWER QUESTIONS (2-3 Marks)
## ═══════════════════════════════════════

### Q11. Explain IMPORT/EXPORT and their purposes.

**Answer:**

**EXPORT (exp):**
Data ko database se file mein extract karta hai.

```bash
# Basic syntax
exp userid/password@database file=export.dmp
```

**Main Uses:**
1. **Backup** - Logical backup of data
2. **Migration** - Move data between databases
3. **Archiving** - Keep historical data
4. **Sharing** - Share data with other systems

---

**IMPORT (imp):**
File se data ko database mein load karta hai.

```bash
# Basic syntax
imp userid/password@database file=export.dmp
```

**Main Uses:**
1. **Restore** - Recover exported data
2. **Load** - Import data from other sources
3. **Copy** - Duplicate data between schemas

> **Hinglish Tip**: EXPORT = "Ghar se bahar nikalna", IMPORT = "Ghar Mein Anaa"

---

### Q12. Explain different modes of EXPORT.

**Answer:**

**1. Full Export (FULL=Y):**
```bash
exp system/manager FULL=Y FILE=full.dmp LOG=full.log
```
- Pooore database ko export karta hai
- All schemas, tables, indexes, etc.
- System privilege chahiye

---

**2. User Export (OWNER=username):**
```bash
exp scott/tiger OWNER=scott FILE=scott.dmp
```
- Sirf ek user ke objects export
- User's tables, indexes, views, etc.
- Own data and structures

---

**3. Table Export (TABLES=tablename):**
```bash
exp scott/tiger TABLES=emp,dept FILE=tables.dmp
```
- Specific tables export
- Multiple tables comma-separated
- Partition exports bhi possible

---

**4. Tablespace Export:**
```bash
exp \"sys/ AS SYDBA\" TABLESPACES=users FILE=ts.dmp
```
- Tablespace level export
- All objects in tablespace

---

### Q13. Explain IMPORT with different options.

**Answer:**

**Basic Import:**
```bash
imp scott/tiger FILE=exp.dmp
```

**Import into specific tables:**
```bash
imp scott/tiger FILE=exp.dmp TABLES=emp
```

**Import with different table name:**
```bash
imp scott/tiger FILE=exp.dmp TABLES=emp REMAP_TABLE=emp:emp_new
```

**Import from different user:**
```bash
imp system/manager FILE=exp.dmp FROMUSER=scott TOUSER=hr
```

**Import with ignore errors:**
```bash
imp scott/tiger FILE=exp.dmp IGNORE=Y
```

**Selective import:**
```bash
imp scott/tiger FILE=exp.dmp ROWS=Y
```

| Parameter | Use |
|-----------|-----|
| SHOW | Display only (no import) |
| IGNORE | Ignore create errors |
| GRANTS | Import privileges |
| INDEXES | Import indexes |
| CONSTRAINTS | Import constraints |
| ROWS | Import data (Y/N) |

---

### Q14. Explain SHOW and INDEXFILE options.

**Answer:**

**SHOW Option:**
```bash
# Only show what would be imported
imp userid/password FILE=exp.dmp SHOW=Y
```
- Display contents WITHOUT importing
- Shows DDL and DML statements
- Useful for testing

**Example Output:**
```
. . importing SCOTT's "DEPT" table
CREATE TABLE "DEPT" ("DEPTNO" NUMBER(2,0), "DNAME" VARCHAR2(14), ...
. . importing SCOTT's "EMP" table
INSERT INTO "EMP" ...
```

---

**INDEXFILE Option:**
```bash
# Generate index creation script
imp userid/password FILE=exp.dmp INDEXFILE=indexes.sql
```
- Creates file with CREATE INDEX statements
- Indexes NOT created during import
- Run separately after import

**Generated File Example:**
```sql
-- indexfile.sql
CREATE INDEX "IDX_EMP_DEPT" ON TABLE "EMP" ("DEPT_NO") ;
CREATE UNIQUE INDEX "PK_EMP" ON TABLE "EMP" ("EMP_ID") ;
```

**Usage:**
1. Review indexes
2. Modify if needed
3. Run manually: @indexes.sql

> **Hinglish Tip**: INDEXFILE = "Indexon ka proposal" (documents ready, execute manually)

---

### Q15. Explain SQL*Loader Control File structure.

**Answer:**

**Control File Structure:**

```sql
-- load_employees.ctl
LOAD DATA
INFILE 'employees.txt'           -- Data file name
BADFILE 'employees.bad'          -- Bad records file
DISCARDFILE 'employees.dsc'      -- Discarded records

INTO TABLE employees             -- Target table
FIELDS TERMINATED BY ','         -- Delimiter
OPTIONALLY ENCLOSED BY '"'      -- Optional quotes

(                               -- Column mapping
  emp_id,
  emp_name,
  hire_date "SYSDATE",
  salary
)
```

**Key Clauses:**

| Clause | Purpose |
|--------|---------|
| LOAD DATA | Start of control file |
| INFILE | Input data file |
| INTO TABLE | Target table |
| FIELDS TERMINATED BY | Column delimiter |
| TRAILING NULLCOLS | Allow missing columns |

**Example Data File (employees.txt):**
```
100,John,2024-01-15,50000
101,Alice,2024-02-20,60000
102,Bob,2024-03-10,55000
```

---

## ═══════════════════════════════════════
## PART C: SQL*LOADER DETAILS
## ═══════════════════════════════════════

### Q16. Explain SQL*Loader components.

**Answer:**

```
┌─────────────────────────────────────────────┐
│           SQL*LOADER PROCESS                │
├─────────────────────────────────────────────┤
│                                             │
│  1. Control File (.ctl)                     │
│     • Table structure                        │
│     • Data file location                     │
│     • Field formats                         │
│                                             │
│  2. Data File (.dat/.txt)                    │
│     • Raw data to load                       │
│     • Can be in various formats            │
│                                             │
│  3. Log File (.log)                         │
│     • Summary of load                       │
│     • Errors and warnings                  │
│                                             │
│  4. Bad File (.bad)                         │
│     • Rejected records                     │
│     • Invalid data                         │
│                                             │
│  5. Discard File (.dsc)                    │
│     • Records not loaded                   │
│     • Didn't meet conditions               │
└─────────────────────────────────────────────┘
```

**Flow:**
```
Control File ─────┐
                  ├──→ SQL*Loader ──→ Database
Data File ────────┘       │
                          ↓
                    Log File (summary)
                    Bad File (rejected)
                    Discard File (skipped)
```

---

### Q17. Explain Conventional vs Direct Path Loading.

**Answer:**

**Conventional Path Loading:**
```sql
-- Default method
sqlldr scott/tiger control=load.ctl
```
- Uses standard SQL INSERT
- Goes through database buffer cache
- Fires triggers
- Enforces constraints
- Slower but safer
- Supports all features

**Direct Path Loading:**
```sql
-- Use DIRECT=TRUE
sqlldr scott/tiger control=load.ctl DIRECT=TRUE
```
- Bypasses buffer cache
- Writes directly to datafiles
- Array insert (faster)
- Minimal redo logging
- Skips some integrity checks

**Comparison:**

| Feature | Conventional | Direct Path |
|---------|-------------|-------------|
| Speed | Slower | Faster (10-50x) |
| Triggers | ✅ Fire | ❌ Skip |
| Constraints | ✅ Checked | ❌ Minimal |
| Indices | Maintained | Rebuild needed |
| Locking | Minimal | Table-level |
| redo logging | Full | Minimal |
| Parallel | No | Yes |

---

### Q18. Explain SQL*Loader Examples.

**Example 1: CSV Loading:**
```sql
-- control.ctl
LOAD DATA
INFILE 'data.csv'
BADFILE 'data.bad'
INTO TABLE employees
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
(
  emp_id,
  emp_name,
  dept_id,
  salary,
  hire_date
)

-- Run
sqlldr scott/tiger control=control.ctl
```

---

**Example 2: Fixed Position Loading:**
```sql
-- control.ctl
LOAD DATA
INFILE 'fixed_data.txt'
INTO TABLE employees
(
  emp_id    POSITION(1:4)   CHAR,
  emp_name POSITION(5:24)   CHAR,
  dept_id  POSITION(25:26)  CHAR,
  salary   POSITION(27:35)  CHAR
)

-- Run
sqlldr scott/tiger control=control.ctl
```

---

**Example 3: Loading Multiple Tables:**
```sql
-- control.ctl
LOAD DATA
INFILE 'order_data.txt'
INTO TABLE orders
WHEN (1:1) = 'O'
(
  order_id   POSITION(1:10),
  order_date POSITION(11:20),
  amount    POSITION(21:30)
)

INTO TABLE order_items
WHEN (1:1) = 'I'
(
  order_id   POSITION(1:10),
  item_id   POSITION(11:20),
  qty       POSITION(21:25)
)
```

---

**Example 4: Direct Path Loading:**
```sql
-- control.ctl
LOAD DATA
INFILE 'large_data.txt'
INTO TABLE large_table
INSERT
FIELDS TERMINATED BY '|'
(
  col1,
  col2,
  col3
)

-- Run with direct path
sqlldr scott/tiger control=control.ctl DIRECT=TRUE
```

---

## ═══════════════════════════════════════
## PART D: PRACTICAL EXAMPLES
## ��══════════════════════════════════════

### Q19. Complete Import/Export Walkthrough.

**Answer:**

**Export Scenario 1: Single Table**
```bash
# Export employees table
exp scott/tiger FILE=emp.dmp TABLES=emp LOG=emp.log

# Check log
cat emp.log
```

---

**Export Scenario 2: Multiple Tables**
```bash
# Export emp and dept
exp scott/tiger TABLES=emp,dept,salgrade FILE=multi.dmp

# Import to different schema
imp system/manager FILE=multi.dmp FROMUSER=scott TOUSER=hr
```

---

**Export Scenario 3: Schema Export**
```bash
# Export user's full schema
exp scott/tiger OWNER=scott FILE=scott_full.dmp GRANTS=Y INDEXES=Y

# Import with remap
imp system/manager FILE=scott_full.dmp FROMUSER=scott TOUSER=hr
```

---

**Example Control File for SQL*Loader:**

```sql
-- emp_load.ctl
LOAD DATA
CHARACTERSET AL32UTF8
INFILE 'emp_data.txt'
BADFILE 'emp_bad.txt'
DISCARDFILE 'emp_dis.txt'

INTO TABLE employees
INSERT
WHEN EMP_ID != BLANKS
FIELDS TERMINATED BY '|' 
TRAILING NULLCOLS
(
  EMP_ID,
  EMP_NAME "UPPER(:EMP_NAME)",
  EMAIL,
  PHONE,
  HIRE_DATE "TO_DATE(:HIRE_DATE,'YYYY-MM-DD')",
  SALARY,
  DEPT_ID "NVL(:DEPT_ID,10)"
)

-- Data file (emp_data.txt):
100|John|john@email.com|555-1234|2024-01-15|50000|10
101|Alice|alice@email.com|555-5678|2024-02-20|60000|
102|Bob||555-9999|2024-03-10|55000|20
```

**Running SQL*Loader:**
```bash
# Conventional path
sqlldr scott/tiger control=emp_load.ctl log=emp.log

# Direct path (faster)
sqlldr scott/tiger control=emp_load.ctl direct=true
```

---

### Q20. Common Import/Export Errors and Solutions.

**Answer:**

**Error 1: Import terminates with IMP-00015**
```
IMP-00015: following statement failed because object already exists
```
**Solution:**
```bash
imp userid/pass FILE=file.dmp IGNORE=Y
# OR
imp userid/pass FILE=file.dmp TABLE_EXISTS_ACTION=REPLACE
```

---

**Error 2: IMP-00003: Oracle error encountered**
```
ORA-00001: unique constraint violated
```
**Solution:**
```bash
imp userid/pass FILE=file.dmp IGNORE=Y
# OR export only without constraints
exp userid/pass FILE=file.dmp CONSTRAINS=N
```

---

**Error 3: IMP-00019: Row rejected due to Oracle error**
```
ORA-12899: value too large for column
```
**Solution:**
- Check data file format
- Increase column size in table
- Use appropriate data types

---

**Error 4: SQL*Loader-504: Error accessing**
```
SQL*Loader-504: Error accessing LBAC, label file is required
```
**Solution:**
- Check control file path
- Verify data file exists

---

**Error 5: Bad file records**
```
Record 100:  Rejected - Table EMPLOYEES
ORA-01722: invalid number
```
**Solution:**
- Check data in bad file
- Fix data format
- Use appropriate field definitions

---

## ═══════════════════════════════════════
## QUICK REVISION SUMMARY
## ═══════════════════════════════════════

### Must Remember Points:

**Export Modes:**
- FULL = Entire database
- USER = Schema level
- TABLES = Specific tables

**Command Syntax:**
```bash
# Export
exp user/pass FILE=exp.dmp LOG=logfile.log

# Import  
imp user/pass FILE=exp.dmp LOG=logfile.log
```

**SQL*Loader:**
- Control file (.ctl) = Instructions
- Data file = Input file
- Log = Summary
- Bad = Rejected records

**Key Parameters:**
- SHOW = Preview import
- INDEXFILE = Generate DDL
- IGNORE = Continue on errors
- DIRECT = Fast loading

**Conventional vs Direct:**
- Conventional: Uses SQL, fires triggers
- Direct: Faster, skips some checks

---

## IMPORTANT COMMANDS

### Export Commands:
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

### Import Commands:
```bash
# Full import
imp system/manager FULL=Y FILE=full.dmp

# Import specific tables
imp scott/tiger TABLES=emp FILE=tables.dmp

# Import with ignore
imp scott/tiger FILE=file.dmp IGNORE=Y

# Show contents
imp scott/tiger FILE=file.dmp SHOW=Y

# Indexfile
imp scott/tiger FILE=file.dmp INDEXFILE=idx.sql
```

### SQL*Loader Commands:
```bash
# Basic load
sqlldr scott/tiger control=load.ctl

# Direct path
sqlldr scott/tiger control=load.ctl direct=true

# With parallel
sqlldr scott/tiger control=load.ctl direct=true parallel=2
```

---

**END OF UNIT 3 QUESTION BANK**
**18 Marks | All Topics Covered**

---

*📌 Focus Areas: EXPORT modes (2-3 marks), IMPORT parameters (2-3 marks), SHOW/INDEXFILE (2 marks), SQL*Loader (4-5 marks), Conventional vs Direct (2-3 marks)*