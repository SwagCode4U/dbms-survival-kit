# 🚀 DBMS Ultimate Cheat Sheet
## Advance Database Architecture 
### M.Sc.(CA&IT) SEMESTER - IV | 70 Marks

---

## ⚡ QUICK REFERENCE (Must Remember)

### Oracle Instance vs Database
| Instance | Database |
|----------|----------|
| SGA + Background Processes | Physical Files |
| RAM (Temporary) | Disk (Permanent) |
| STARTUP NOMOUNT | Files on Disk |
| Can exist without DB | Can't work without Instance |

### SGA Components (记忆口诀: "B S R L")
- **B**uffer Cache - Data blocks cache
- **S**hared Pool - SQL + Dictionary cache
- **R**edo Log Buffer - Changes logged
- **L**arge Pool - RMAN, Parallel queries

### Background Processes (记忆: "P S D L C A")
- **P**MON - Process Monitor (cleanup)
- **S**MON - System Monitor (recovery)
- **D**BWR - Database Writer (write data)
- **L**GWR - Log Writer (write logs)
- **C**KPT - Checkpoint
- **A**RCH - Archiver (if archivelog)

### Startup Stages
```
SHUTDOWN → NOMOUNT (Instance) → MOUNT (Control) → OPEN (Full)
```

---

## 🎯 MOST ASKED QUESTIONS (India Exams)

### Q1: Difference between Instance and Database? (3 marks)
> **Answer**: Instance = Memory (SGA) + Processes in RAM (temporary). Database = Physical files (datafiles, control files, redo logs) on disk (permanent). Instance can start without database (NOMOUNT), but database cannot work without instance.

---

### Q2: What is Data Dictionary? (2-3 marks)
> **Answer**: Read-only collection of tables/views storing database metadata (objects, users, privileges). Owned by SYS schema. Created automatically. Important views: DBA_TABLES, DBA_USERS, DBA_DATA_FILES.

---

### Q3: Types of Locks in Oracle? (3 marks)
> **Answer**: 
> - **Row-level (TX)**: Lock specific row during DML
> - **Table-level (TM)**: Lock entire table
> - **Modes**: RS (Row Share), RX (Row Exclusive), S (Share), X (Exclusive)

---

### Q4: Conventional vs Direct Path Loading? (3 marks)
> **Answer**:
> | Conventional | Direct Path |
> |-------------|-------------|
> | Uses SQL INSERT | Bypasses SQL layer |
> | Fires triggers | Skips triggers |
> | Checks constraints | Minimal checks |
> | Slower | 10-50x faster |

---

### Q5: Cold Backup vs Hot Backup? (3 marks)
> **Answer**:
> - **Cold Backup**: Database shutdown, copy all files, no downtime not allowed
> - **Hot Backup**: Database running + ARCHIVELOG mode, tablespace level backup, 24/7 systems

---

### Q6: What is Trigger? Write syntax? (4 marks)
> **Answer**: Program that fires automatically on DML events (INSERT/UPDATE/DELETE)
```sql
CREATE OR REPLACE TRIGGER trg_name
[BEFORE|AFTER] [INSERT|UPDATE|DELETE] ON table
FOR EACH ROW
BEGIN
  -- code
END;
/
```

---

### Q7: Difference between Procedure and Function? (3 marks)
> **Answer**:
> | Procedure | Function |
> |-----------|----------|
> | Optional RETURN | Must RETURN value |
> | EXEC to call | Use in SELECT |
> | Can do DML | Cannot in SQL |
> | Output via OUT param | Returns directly |

---

### Q8: What is Cursor? Types? (3 marks)
> **Answer**: Pointer to result set for row-by-row processing
> - **Implicit**: Automatic (for loops, DML)
> - **Explicit**: Manual (DECLARE, OPEN, FETCH, CLOSE)
> - **Attributes**: %FOUND, %NOTFOUND, %ROWCOUNT, %ISOPEN

---

### Q9: Export Modes? (2 marks)
> **Answer**:
> - **FULL=Y**: Entire database
> - **OWNER=username**: Schema level
> - **TABLES=tablename**: Specific tables

---

### Q10: v$lock View? (2 marks)
> **Answer**: Shows current locks in database
```sql
SELECT sid, type, lmode, block FROM v$lock;
-- sid=session, lmode=lock mode, block=blocking?
```

---

## 📊 MARKS DISTRIBUTION (Quick Look)

| Topic | Marks | Priority |
|-------|-------|----------|
| Instance vs Database | 3 | 🔴 High |
| SGA Components | 3 | 🔴 High |
| Data Dictionary | 3 | 🔴 High |
| Background Processes | 2-3 | 🟡 Medium |
| Startup Stages | 2 | 🟢 Easy |
| PL/SQL Cursors | 3 | 🔴 High |
| Triggers | 3-4 | 🔴 High |
| Procedures/Functions | 3 | 🔴 High |
| EXPORT/IMPORT | 3-4 | 🔴 High |
| SQL*Loader | 4-5 | 🔴 High |
| Locks | 3 | 🔴 High |
| Backup/Recovery | 3-4 | 🔴 High |
| Performance Tuning | 2-3 | 🟡 Medium |

---

## 💻 COMMANDS QUICK REFERENCE

### SQL*Plus
```sql
@filename      -- Run script
SPOOL file.txt -- Save output
DESC table     -- Show structure
SET ECHO OFF   -- Hide commands
SET TIMING ON  -- Show time
GET filename   -- Load file into buffer
SAVE filename  -- Save buffer to file
LIST           -- Show buffer content
```

### Startup/Shutdown
```sql
STARTUP NOMOUNT;
STARTUP MOUNT;
STARTUP OPEN;
SHUTDOWN IMMEDIATE;
```

### Export
```bash
exp user/pass FULL=Y FILE=full.dmp
exp user/pass TABLES=emp FILE=emp.dmp
exp user/pass OWNER=scott FILE=scott.dmp
```

### Import
```bash
imp user/pass FILE=file.dmp SHOW=Y        -- Preview
imp user/pass FILE=file.dmp IGNORE=Y      -- Ignore errors
imp user/pass FILE=file.dmp INDEXFILE=.sql-- Create indexes
```

### SQL*Loader
```bash
sqlldr user/pass control=file.ctl                     -- Normal
sqlldr user/pass control=file.ctl DIRECT=TRUE        -- Direct
sqlldr user/pass control=file.ctl LOG=load.log       -- With log

-- LOAD parameter: Load only n records
-- INFILE * : Inline data in control file
-- BEGINDATA: Start of inline data
```

### Inline Data Example
```sql
LOAD DATA
INFILE *  -- Inline data
INTO TABLE employees
FIELDS TERMINATED BY ','
(emp_id, emp_name, salary)
BEGINDATA
100,John,50000
101,Alice,60000
```

### Backup
```sql
ALTER TABLESPACE users BEGIN BACKUP;  -- Hot backup start
-- copy datafile
ALTER TABLESPACE users END BACKUP;     -- Hot backup end
ALTER DATABASE BACKUP CONTROLFILE TO '/backup/ctl.bak';
```

### User Management
```sql
-- Change password
ALTER USER username IDENTIFIED BY new_password;
PASSWORD;  -- Change own password

-- Create role
CREATE ROLE role_name;
GRANT privilege TO role_name;
GRANT role_name TO user;
```

### Tablespace
```sql
-- Put tablespace offline/online
ALTER TABLESPACE users OFFLINE;
ALTER TABLESPACE users ONLINE;

-- PCTINCREASE: autoextension percentage (0 = no autoextend)
```

### Package & Trigger
```sql
-- Drop package body
DROP PACKAGE BODY package_name;
DROP PACKAGE package_name;  -- full package

-- Trigger system events
CREATE TRIGGER trg_logon AFTER LOGON ON SCHEMA
BEGIN
  -- Audit code
END;
/
```

### Latch Request Modes
- **Willing to Wait**: Default (tries again if busy)
- **Nowait**: Returns immediately if busy

### SQL*Plus Commands
```sql
GET filename      -- Load file into buffer
SAVE filename     -- Save buffer to file
LIST              -- Show buffer content
RUN               -- Run buffer contents
EDIT              -- Edit buffer
CLEAR BUFFER      -- Clear buffer
```

### Trigger Drop
```sql
DROP TRIGGER trigger_name;
-- or
DROP TRIGGER schema.trigger_name;
```

### SQL*Loader LOAD Parameter
- LOAD n: Load only n records
- Default: Load all records

### Fragmented Tablespace
```sql
-- Check fragmentation
SELECT tablespace_name, SUM(bytes), COUNT(*) 
FROM dba_free_space GROUP BY tablespace_name;

-- Coalesce
ALTER TABLESPACE users COALESCE;
```

---

### Locks
```sql
SELECT * FROM v$lock;                    -- All locks
SELECT * FROM v$locked_object;           -- Locked objects
ALTER SYSTEM KILL SESSION 'sid,serial#'; -- Kill session
```

---

## 🔑 KEY CONCEPTS ONE-LINERS

### Unit 1
- Instance = SGA + Background Processes (RAM)
- Database = Datafiles + Controlfiles + Redologs (Disk)
- SYS = Data dictionary owner (highest priv)
- SYSTEM = Additional admin tables
- OFA = Optimal Flexible Architecture
- Tablespace → Segment → Extent → Block

### Unit 2
- Cursor = Pointer to result set
- Trigger = Auto-fire on DML events
- Procedure = Task performer (no return mandatory)
- Function = Calculator (must return)
- Package = Group related procedures/functions
- Exception = Error handling (NO_DATA_FOUND, TOO_MANY_ROWS)

### Unit 3
- EXPORT = Database → .dmp file
- IMPORT = .dmp file → Database
- SQL*Loader = Load external files to DB
- Control file = Instructions for loading
- Conventional = Uses SQL (slow, complete checks)
- Direct = Fast, skips some checks

### Unit 4
- Lock = Concurrent access control
- Latch = Light memory lock (faster than lock)
- Deadlock = Circular wait (auto-resolved by Oracle)
- Cold backup = Database down
- Hot backup = Database up + ARCHIVELOG
- Recovery = Restore + Apply redo logs

### Additional Exam Terms
- **DBA**: Database Administrator - manages database
- **LGWR**: Log Writer - writes redo logs to disk
- **Dirty Blocks**: Modified blocks not yet written to disk
- **Pinned Blocks**: Currently being used
- **PCTINCREASE**: % growth when tablespace autoextends
- **Logical Data**: User-view data (independent of physical)
- **Physical Data**: Actual storage on disk
- **Default EXP file**: expdat.dmp
- **SQLLDR required**: control file + data file
- **System Events**: LOGON, LOGOFF, STARTUP, SHUTDOWN
- **SGA**: System Global Area - shared memory
- **PMON**: Process Monitor - cleans up failed processes
- **DBWR**: Database Writer - writes dirty blocks to disk
- **SMON**: System Monitor - instance recovery
- **Data files extension**: .dbf
- **Dispatcher**: Used in Shared Server (MTS), NOT dedicated
- **GET command**: Load file into SQL*Plus buffer
- **LOAD parameter**: Number of records to load in SQL*Loader
- **Fragmented Tablespace**: Coalesce with ALTER TABLESPACE COALESCE

---

## 📝 PROMINENT EXAM PATTERNS (India)

### Short Answer (2-3 marks)
- Define Oracle Instance
- Types of cursors
- Difference between procedure and function
- What is trigger?
- Export modes
- Types of locks

### Long Answer (4-5 marks)
- Explain Oracle Instance Architecture with diagram
- Explain PL/SQL cursors with example
- Explain SQL*Loader with control file
- Explain backup and recovery types
- Explain performance tuning

### Application/SQL Based
- Write PL/SQL block with cursor
- Create trigger for audit
- Write control file for SQL*Loader
- Query to find locked objects

---

## 🎓 PRO TIPS

1. **Diagrams matter**: Draw architecture diagrams for Unit 1 & 4
2. **SQL examples**: Always include examples in answers
3. **Hinglish remember**: "Instance = Engine, Database = Car"
4. **Time management**: 1.5 min per mark
5. **Points format**: Write in bullet points, not paragraphs

---

## ✅ PRE-EXAM QUICK REVISION

### Must memorize:
- [ ] Instance vs Database difference
- [ ] SGA 4 components
- [ ] 6 background processes
- [ ] Data Dictionary views
- [ ] Cursor types + attributes
- [ ] Trigger syntax + types
- [ ] Procedure vs Function
- [ ] EXPORT/IMPORT modes
- [ ] SQL*Loader control file
- [ ] Lock types
- [ ] Cold vs Hot backup
- [ ] Recovery types

### Exam Specific (April 2025):
- [ ] DBA definition
- [ ] Dirty blocks in Buffer Cache
- [ ] Change password: ALTER USER / PASSWORD
- [ ] System database objects (tables, indexes, views)
- [ ] Manual lock: LOCK TABLE IN EXCLUSIVE MODE
- [ ] Latches: Automatic
- [ ] LGWR = Log Writer
- [ ] Tablespace offline/online
- [ ] %ISOPEN cursor attribute
- [ ] Discard file contents
- [ ] Default EXP file: expdat.dmp
- [ ] Trigger system events (LOGON, LOGOFF, etc.)
- [ ] Drop package body
- [ ] PCTINCREASE definition
- [ ] SQLLDR compulsory: control + data file
- [ ] Logical vs Physical data
- [ ] Latch request modes (Willing to Wait, Nowait)

### Exam Specific (April 2024):
- [ ] SGA definition
- [ ] Dispatcher: NOT used in dedicated connection (False)
- [ ] Datafiles contain original data
- [ ] DBWR writes dirty blocks
- [ ] INIT.ORA parameter: db_name
- [ ] Pinned blocks in Buffer Cache
- [ ] SQL*Plus GET command
- [ ] PMON = Process Monitor
- [ ] FOR EACH ROW = Row trigger
- [ ] Default mode in Procedure: IN
- [ ] %ISFOUND checks rows found
- [ ] Exception = Error handling
- [ ] DROP TRIGGER syntax
- [ ] Data file extension: .dbf
- [ ] Default mode in Function: IN
- [ ] FOR EACH ROW used in: Row trigger
- [ ] LOAD parameter in SQL*Loader (records to load)
- [ ] Discard file input? FALSE
- [ ] Fragmented tablespace: COALESCE

---

**🎉 All The Best For Your Exam!**

*Made with ❤️ by [@mit](https://github.com/SwagCode4U)*
*Total: 70 Marks | 4 Units | Complete Coverage*
