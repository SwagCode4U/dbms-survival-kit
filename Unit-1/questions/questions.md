# Unit 1: Practice Questions

## Multiple Choice Questions

### Q1. What is an Oracle Instance?
- A) A physical database on disk
- B) Memory structures + Background processes ✅
- C) Only the database files
- D) A user schema

### Q2. What is the main difference between Instance and Database?
- A) No difference
- B) Instance is on disk, Database is in RAM
- C) Instance is in RAM (temporary), Database is on disk (permanent) ✅
- D) Database is software, Instance is hardware

### Q3. Which is NOT a component of SGA?
- A) Buffer Cache
- B) Shared Pool
- C) PGA ✅
- D) Redo Log Buffer

### Q4. What are the mandatory background processes in Oracle?
- A) Only PMON and SMON
- B) PMON, SMON, DBWR, LGWR ✅
- C) All processes are optional
- D) Only DBWR

### Q5. Which schema owns the data dictionary?
- A) SYSTEM
- B) SYS ✅
- C) SCOTT
- D) SYS and SYSTEM both

### Q6. What is the smallest storage unit in Oracle?
- A) Extent
- B) Segment
- C) Data Block ✅
- D) Tablespace

### Q7. What is OFA stands for?
- A) Oracle Flexible Architecture
- B) Optimal Flexible Architecture ✅
- C) Oracle File Architecture
- D) Optimal File Arrangement

### Q8. Which command starts Oracle instance without mounting database?
- A) STARTUP MOUNT
- B) STARTUP NOMOUNT ✅
- C) STARTUP OPEN
- D) STARTUP FORCE

### Q9. What type of segment stores table data?
- A) Index Segment
- B) Data Segment ✅
- C) Undo Segment
- D) Temporary Segment

### Q10. Which view shows all tables in the database?
- A) USER_TABLES
- B) ALL_TABLES
- C) DBA_TABLES ✅
- D) V$TABLES

---

## 📋 EXAM 2024 & 2025 - One Mark Questions

### April 2024 (1 Mark Each):
1. **SGA** → System Global Area - shared memory region in Oracle
2. **Dispatcher process is used in dedicated connection** → **False** (used in Shared Server/MTS)
3. **Files contain original data of database** → Datafiles (.dbf)
4. **Background process writes dirty block** → DBWR (Database Writer)
5. **Parameter in INIT.ORA to set database name** → `db_name`
6. **In which buffer, pinned blocks are found?** → Buffer Cache
7. **SQL*PLUS GET command** → Loads a file into SQL*Plus buffer
8. **PMON** → Process Monitor - cleans up failed processes

### April 2025 (1 Mark Each):
1. **What is DBA?** → Database Administrator
2. **In which buffer, dirty and pinned blocks are stored?** → Buffer Cache
3. **SQL command to change user's own password** → `PASSWORD` command
4. **List out name of system database objects** → Tables, Indexes, Views, Sequences
5. **Which SQL statement is used to lock table manually?** → `LOCK TABLE IN EXCLUSIVE MODE`
6. **Are latches acquired automatically or manually?** → Automatically
7. **What is LGWR?** → Log Writer - writes redo logs to disk

---

## Short Answer Questions

### Q11. Define Oracle Instance and Database. How are they different?

**Answer:**
- **Oracle Instance**: Memory structures (SGA) + Background processes in RAM (temporary)
- **Oracle Database**: Physical files (datafiles, control files, redo logs) on disk (permanent)
- Instance can exist without database (NOMOUNT), database cannot work without instance

### Q12. Explain the components of Oracle Database Architecture.

**Answer:**
1. **Memory Structures**: SGA (Buffer Cache, Shared Pool, Redo Log Buffer, Large Pool) + PGA
2. **Background Processes**: PMON, SMON, DBWR, LGWR, CKPT, ARCH, RECO
3. **Physical Storage**: Datafiles, Control Files, Redo Logs

### Q13. What are the types of Database Segments?

**Answer:**
- **Data Segment**: Table data
- **Index Segment**: Index data
- **Undo Segment**: Rollback information
- **Temporary Segment**: Sort operations
- **Bootstrap Segment**: Data dictionary cache

### Q14. What is Oracle Data Dictionary? Explain its importance.

**Answer:**
- Read-only tables/views storing metadata about database objects
- Owned by SYS schema
- **Importance**: Tracks objects, security, query parsing, recovery

### Q15. Explain the steps to create your first Oracle database.

**Answer:**
1. Set ORACLE_SID and environment
2. Create init parameter file with `db_name` parameter
3. STARTUP NOMOUNT
4. CREATE DATABASE command
5. Run catalog.sql and catproc.sql
6. ALTER DATABASE OPEN

### Q16. What is Optimal Flexible Architecture (OFA)?

**Answer:**
- Standard directory structure for Oracle
- Separates software, datafiles, logs, archives
- Example: /u01 (software), /u02 (data), /u03 (logs), /u04 (archive)

---

## True/False Quick Reference (Exam 2024 & 2025)

| Statement | Answer |
|-----------|--------|
| Dispatcher used in dedicated connection | ❌ False |
| DBWR writes dirty blocks | ✅ True |
| Pinned blocks in Buffer Cache | ✅ True |
| Latches acquired automatically | ✅ True |
| Latches acquired by OS (not Oracle) | ❌ False (by Oracle) |
| Background process writes dirty block | ✅ True (DBWR) |

---

## Long Answer Questions

### Q17. Explain Oracle Instance Architecture in detail with diagram.

**Answer:**
```
┌─────────────────────────────────────────────┐
│              ORACLE INSTANCE (RAM)           │
├─────────────────────────────────────────────┤
│  SGA:                                        │
│  ├── Database Buffer Cache                  │
│  ├── Shared Pool                            │
│  ├── Redo Log Buffer                        │
│  └── Large Pool                             │
│                                              │
│  Background Processes:                      │
│  PMON SMON DBWR LGWR CKPT ARCH              │
└─────────────────────────────────────────────┘
               ↓ I/O
┌─────────────────────────────────────────────┐
│              ORACLE DATABASE (DISK)          │
├─────────────────────────────────────────────┤
│  Datafiles | Control Files | Redo Logs       │
└─────────────────────────────────────────────┘
```

### Q18. Explain the three states of database startup.

**Answer:**
- **NOMOUNT**: Instance created, no database mounted
- **MOUNT**: Database mounted, control file opened
- **OPEN**: Full database accessible to users

### Q19. Explain LGWR, DBWR & SMON (Exam 2024 - 5 marks)

**Answer:**
- **LGWR (Log Writer)**: Writes redo log buffer contents to online redo log files. It writes transaction changes for recovery purposes.
- **DBWR (Database Writer)**: Writes dirty (modified) buffers from buffer cache to datafiles. It performs lazy writing.
- **SMON (System Monitor)**: Performs instance recovery at startup, cleans up temporary segments, coalesces free space.

### Q20. Explain Oracle Complex Memory Structure (Exam 2024 - 5 marks)

**Answer:**
```
SGA (System Global Area) - Shared by all processes
├── Database Buffer Cache - Caches data blocks
├── Shared Pool
│   ├── Library Cache - Parsed SQL, PL/SQL
│   └── Data Dictionary Cache - Metadata
├── Redo Log Buffer - Transaction changes
└── Large Pool - RMAN, parallel queries

PGA (Program Global Area) - Private to each process
├── Sort Area - Sorting operations
├── Hash Area - Hash joins
└── Session Memory - Session variables
```

---

## 2-3 Mark Questions from Exam Papers

### Explain SGA (2024)
**Answer**: System Global Area is a shared memory region that contains data and control information for one Oracle instance. Components: Buffer Cache, Shared Pool, Redo Log Buffer, Large Pool.

### Explain User Database Objects (2024 & 2025)
**Answer**: Tables, Views, Indexes, Sequences, Synonyms, Procedures, Functions, Packages, Triggers, Types, Materialized Views

### What is DBA?
**Answer**: Database Administrator - A person responsible for managing, maintaining, backing up, and securing the Oracle database.

---

*For detailed answers with Hinglish explanations, see the main study material (Unit1_Oracle_Instance_Architecture.md)*