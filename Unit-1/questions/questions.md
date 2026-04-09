# Unit 1: Practice Questions

## Multiple Choice Questions

### Q1. What is an Oracle Instance?
- A) A physical database on disk
- B) Memory structures + Background processes ✓
- C) Only the database files
- D) A user schema

### Q2. What is the main difference between Instance and Database?
- A) No difference
- B) Instance is on disk, Database is in RAM
- C) Instance is in RAM (temporary), Database is on disk (permanent) ✓
- D) Database is software, Instance is hardware

### Q3. Which is NOT a component of SGA?
- A) Buffer Cache
- B) Shared Pool
- C) PGA ✓
- D) Redo Log Buffer

### Q4. What are the mandatory background processes in Oracle?
- A) Only PMON and SMON
- B) PMON, SMON, DBWR, LGWR ✓
- C) All processes are optional
- D) Only DBWR

### Q5. Which schema owns the data dictionary?
- A) SYSTEM
- B) SYS ✓
- C) SCOTT
- D) SYS and SYSTEM both

### Q6. What is the smallest storage unit in Oracle?
- A) Extent
- B) Segment
- C) Data Block ✓
- D) Tablespace

### Q7. What is OFA stands for?
- A) Oracle Flexible Architecture
- B) Optimal Flexible Architecture ✓
- C) Oracle File Architecture
- D) Optimal File Arrangement

### Q8. Which command starts Oracle instance without mounting database?
- A) STARTUP MOUNT
- B) STARTUP NOMOUNT ✓
- C) STARTUP OPEN
- D) STARTUP FORCE

### Q9. What type of segment stores table data?
- A) Index Segment
- B) Data Segment ✓
- C) Undo Segment
- D) Temporary Segment

### Q10. Which view shows all tables in the database?
- A) USER_TABLES
- B) ALL_TABLES
- C) DBA_TABLES ✓
- D) V$TABLES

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
2. Create init parameter file
3. STARTUP NOMOUNT
4. CREATE DATABASE command
5. Run catalog.sql and catproc.sql
6. ALTER DATABASE OPEN

### Q16. What is Optimal Flexible Architecture (OFA)?

**Answer:**
- Standard directory structure for Oracle
- Separates software, datafiles, logs, archives
- Example: /u01 (software), /u02 (data), /u03 (logs), /u04 (archive)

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

---

*For detailed answers with Hinglish explanations, see the main study material.*