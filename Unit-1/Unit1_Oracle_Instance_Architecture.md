# 🎯 UNIT 1: The Oracle Instance Architecture
## Question Bank with Hinglish Explanations | 18 Marks

---

## ═══════════════════════════════════════
## PART A: MULTIPLE CHOICE QUESTIONS (MCQs)
## ═══════════════════════════════════════

### Q1. What is an Oracle Instance?
- A) A physical database on disk
- B) Memory structures + Background processes ✅
- C) Only the database files
- D) A user schema

> **Explanation / Samjho:**
> Oracle Instance **SGA (System Global Area)** + **Background Processes** ka combination hai jo RAM mein rehta hai. Jab database start karte ho, tab instance create hota hai.
> // Real life: Car ka engine + battery = instance, car ki body = database

---

### Q2. What is the main difference between Instance and Database?
- A) No difference
- B) Instance is on disk, Database is in RAM
- C) Instance is in RAM (temporary), Database is on disk (permanent) ✅
- D) Database is software, Instance is hardware

> **Explanation / Samjho:**
> Instance **temporary** hai - jab shutdown kare toh gayab ho jata hai. Database **permanent** hai - files disk pe rehti hain.
> // Instance = running engine (RAM), Database = parked car (disk)

---

### Q3. Which is NOT a component of SGA?
- A) Buffer Cache
- B) Shared Pool
- C) PGA ✅
- D) Redo Log Buffer

> **Explanation / Samjho:**
> SGA (System Global Area) mein teen major components hain:
> 1. Database Buffer Cache - data cache karta hai
> 2. Shared Pool - SQL queries aur data dictionary cache
> 3. Redo Log Buffer - changes log karta hai
> 
> PGA (Program Global Area) alag hai - yeh server process ka private memory hai.

---

### Q4. What are the mandatory background processes in Oracle?
- A) Only PMON and SMON
- B) PMON, SMON, DBWR, LGWR ✅
- C) All processes are optional
- D) Only DBWR

> **Explanation / Samjho:**
> 5 mandatory background processes hain:
> 1. **PMON** - Process Monitor (failed processes clean karta hai)
> 2. **SMON** - System Monitor (instance recovery, space coalescing)
> 3. **DBWR** - Database Writer (dirty blocks disk pe likhta hai)
> 4. **LGWR** - Log Writer (redo logs likhta hai)
> 5. **CKPT** - Checkpoint (checkpoint signals DBWR)

---

### Q5. Which schema owns the data dictionary?
- A) SYSTEM
- B) SYS ✅
- C) SCOTT
- D) SYS and SYSTEM both

> **Explanation / Samjho:**
> **SYS** schema core data dictionary tables aur views owns karta hai. SYSTEM schema additional administrative tables ke liye hai.
> // SYS = Prime Minister (most powerful), SYSTEM = Cabinet Minister

---

### Q6. What is the smallest storage unit in Oracle?
- A) Extent
- B) Segment
- C) Data Block ✅
- D) Tablespace

> **Explanation / Samjho:**
> Oracle storage hierarchy:
> ```
> Tablespace (largest)
>    ↓
> Segment
>    ↓
> Extent
>    ↓
> Data Block (smallest - usually 8KB)
> ```
> Data block database ki basic I/O unit hai.

---

### Q7. What is OFA stands for?
- A) Oracle Flexible Architecture
- B) Optimal Flexible Architecture ✅
- C) Oracle File Architecture
- D) Optimal File Arrangement

> **Explanation / Samjho:**
> **OFA (Optimal Flexible Architecture)** Oracle ki recommended directory structure hai jo performance aur manageability ke liye use hoti hai.
> Example: /u01/app/oracle/product/19.0.0/dbhome_1

---

### Q8. Which command starts Oracle instance without mounting database?
- A) STARTUP MOUNT
- B) STARTUP NOMOUNT ✅
- C) STARTUP OPEN
- D) STARTUP FORCE

> **Explanation / Samjho:**
> Three stages of database startup:
> 1. **NOMOUNT** - Sirf instance create hota hai (SGA + processes)
> 2. **MOUNT** - Instance + control files opened
> 3. **OPEN** - Full database accessible

---

### Q9. What type of segment stores table data?
- A) Index Segment
- B) Data Segment ✅
- C) Undo Segment
- D) Temporary Segment

> **Explanation / Samjho:**
> - **Data Segment** = Table data store karta hai
> - **Index Segment** = Indexes store karta hai
> - **Undo Segment** = Rollback information
> - **Temporary Segment** = Sort operations ke liye

---

### Q10. Which view shows all tables in the database?
- A) USER_TABLES
- B) ALL_TABLES
- C) DBA_TABLES ✅
- D) V$TABLES

> **Explanation / Samjho:**
> - **USER_TABLES** = Tables owned by current user
> - **ALL_TABLES** = Tables user access kar sakta hai
> - **DBA_TABLES** = All tables in database (DBA privilege chahiye)
> - **V$TABLES** = Not a valid view

---

## ═══════════════════════════════════════
## PART B: SHORT ANSWER QUESTIONS (2-3 Marks)
## ═══════════════════════════════════════

### Q11. Define Oracle Instance and Database. How are they different?

**Answer:**

**Oracle Instance:**
- Memory structures (SGA + PGA) + Background processes ka combination
- RAM mein rehta hai (temporary)
- Database ko manage karta hai
- STARTUP NOMOUNT se create hota hai

**Oracle Database:**
- Physical files: Datafiles, Control Files, Redo Log Files
- Disk pe rehta hai (permanent)
- Actual data store karta hai

**Key Differences:**
| Instance | Database |
|----------|----------|
| Temporary (RAM) | Permanent (Disk) |
| Can exist without DB (NOMOUNT) | Cannot work without instance |
| Background processes | Physical files |
| Can be started/shutdown | Opens/closes via instance |

> **Hinglish Tip**: Instance = "Running engine", Database = "Garage with cars"

---

### Q12. Explain the components of Oracle Database Architecture.

**Answer:**

**1. Memory Structures:**
```
SGA (System Global Area) - Shared by all processes:
├── Database Buffer Cache  - Cached data blocks
├── Shared Pool            - SQL queries, PL/SQL, dictionary cache
├── Redo Log Buffer        - Changes logged
└── Large Pool             - RMAN, parallel queries

PGA (Program Global Area) - Private to each server process:
├── Sort Area              - Sorting operations
├── Hash Area              - Hash joins
├── Bitmap Merge Area      - Bitmap operations
└── Session Memory         - Session variables
```

**2. Background Processes:**
- **PMON** - Cleanup dead processes
- **SMON** - Instance recovery, cleanup
- **DBWR** - Write dirty buffers
- **LGWR** - Write redo logs
- **CKPT** - Checkpoint process
- **ARCH** - Archive logs (if ARCHIVELOG mode)
- **RECO** - Distributed recovery

**3. Physical Storage:**
```
Database
├── Control Files          - Metadata
├── Datafiles              - Table data
├── Redo Logs              - Transaction logs
└── Archived Logs          - Backup copies
```

---

### Q13. What are the types of Database Segments?

**Answer:**

**1. Data Segment:**
- Stores table data
- Created when table banaya jata hai
- One per table (unless partitioned)

**2. Index Segment:**
- Stores index data
- Created when index banaya jata hai
- Improves query performance

**3. Undo Segment:**
- Stores before-image of data
- Used for:
  - Rollback transactions
  - Read consistent queries
  - Database recovery

**4. Temporary Segment:**
- Created when large sorts/joins happen
- Dropped after operation complete
- Used for ORDER BY, GROUP BY, DISTINCT, etc.

**5. Bootstrap Segment:**
- Located in SYSTEM tablespace
- Contains data dictionary cache
- Created during database creation

---

### Q14. What is Oracle Data Dictionary? Explain its importance.

**Answer:**

**Data Dictionary:**
- Read-only collection of tables and views
- Stores metadata about database
- Owned by SYS schema
- Automatically created during database creation

**Important Views:**

| View | Description |
|------|-------------|
| USER_TABLES | Tables owned by current user |
| ALL_TABLES | Tables accessible to user |
| DBA_TABLES | All tables in database |
| USER_VIEWS | Views owned by user |
| USER_INDEXES | Indexes owned by user |
| USER_CONSTRAINTS | Constraints on user's tables |

**Importance:**
1. **Tracks all database objects** - Tables, indexes, views, etc.
2. **Security** - Stores user privileges and roles
3. **Query parsing** - Validates object existence
4. **Recovery** - Essential for backup/restore
5. **Schema management** - DDL operations use it

> **Hinglish Tip**: Data Dictionary = "Database ki pasport" (sab info usmein)

---

### Q15. Explain the steps to create your first Oracle database.

**Answer:**

**Method 1: Using DBCA (Database Configuration Assistant)**

```bash
# Step 1: Set environment
export ORACLE_SID=ORCL
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1

# Step 2: Run DBCA
dbca
# Follow GUI wizard:
# 1. Create Database
# 2. Custom Database
# 3. Enter SID = ORCL
# 4. Select appropriate options
# 5. Set passwords
# 6. Create
```

**Method 2: Manual Creation**

```sql
-- Step 1: Create init parameter file
cd $ORACLE_HOME/dbs
vi initORCL.ora
```
```
# initORCL.ora
db_name=ORCL
memory_target=500M
processes=150
open_cursors=300
```

```sql
-- Step 2: Startup Nomount
STARTUP NOMOUNT;

-- Step 3: Create Database
CREATE DATABASE ORCL
USER SYS IDENTIFIED BY password1
USER SYSTEM IDENTIFIED BY password2
LOGFILE GROUP 1 ('/u01/oradata/ORCL/redo01.log') SIZE 100M,
        GROUP 2 ('/u01/oradata/ORCL/redo02.log') SIZE 100M,
        GROUP 3 ('/u01/oradata/ORCL/redo03.log') SIZE 100M
MAXLOGFILES 5
MAXLOGMEMBERS 5
MAXLOGHISTORY 100
MAXDATAFILES 100
CHARACTER SET AL32UTF8
NATIONAL CHARACTER SET AL16UTF16
EXTENT MANAGEMENT LOCAL
DATAFILE '/u01/oradata/ORCL/system01.dbf' SIZE 325M
SYSAUX DATAFILE '/u01/oradata/ORCL/sysaux01.dbf' SIZE 325M
DEFAULT TEMPORARY TABLESPACE TEMP
TEMPFILE '/u01/oradata/ORCL/temp01.dbf' SIZE 20M
UNDO TABLESPACE UNDOTBS1
DATAFILE '/u01/oradata/ORCL/undotbs01.dbf' SIZE 200M;
```

```sql
-- Step 4: Run required scripts
@?/rdbms/admin/catalog.sql    -- Data dictionary views
@?/rdbms/admin/catproc.sql    -- PL/SQL packages
@?/sqlplus/admin/pupbld.sql   -- SQL*Plus user profiles

-- Step 5: Open database
ALTER DATABASE OPEN;
```

---

### Q16. What is Optimal Flexible Architecture (OFA)?

**Answer:**

**OFA (Optimal Flexible Architecture)** Oracle ki standard directory structure hai jo:
- Easy administration
- Multiple databases support
- Easy backup/recovery
- Performance optimization

**Standard OFA Structure:**
```
/u01/
  app/
    oracle/
      product/
        19.0.0/
          dbhome_1/          (Oracle Software)

/u02/
  oradata/
    ORCL/                    (Datafiles)
      system01.dbf
      sysaux01.dbf
      undotbs01.dbf
      temp01.dbf
      users01.dbf

/u03/
  oradata/
    ORCL/
      redo01.log
      redo02.log
      redo03.log
      control01.ctl
      control02.ctl

/u04/
  archive/
    ORCL/                    (Archived Logs)
```

**Benefits:**
1. Separate disks = Better I/O performance
2. Easy to identify files
3. Simplified backup/restore
4. Multiple databases supported
5. Easy migration

> **Hinglish Tip**: OFA = "Ek achha plan jahan sab kuch apni jagah pe ho"

---

## ═══════════════════════════════════════
## PART C: LONG ANSWER QUESTIONS (4-5 Marks)
## ═══════════════════════════════════════

### Q17. Explain Oracle Instance Architecture in detail with diagram.

**Answer:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     ORACLE INSTANCE (RAM)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    SGA (System Global Area)              │   │
│  │  ┌─────────────────┐  ┌─────────────────┐               │   │
│  │  │ Database Buffer │  │   Shared Pool   │               │   │
│  │  │     Cache       │  │  ┌───────────┐  │               │   │
│  │  │  (Default 8KB)  │  │  │ Library   │  │               │   │
│  │  │                 │  │  │ Cache     │  │               │   │
│  │  │ Dirty Blocks    │  │  └───────────┘  │               │   │
│  │  │ Clean Blocks    │  │  ┌───────────┐  │               │   │
│  │  │                 │  │  │ Data      │  │               │   │
│  │  └─────────────────┘  │  │ Dictionary│  │               │   │
│  │  ┌─────────────────┐  │  └───────────┘  │               │   │
│  │  │ Redo Log Buffer │  └─────────────────┘               │   │
│  │  │  (Changes Log)  │  ┌─────────────────┐               │   │
│  │  └─────────────────┘  │    Large Pool   │               │   │
│  │                       │  (Parallel,     │               │   │
│  │                       │   RMAN)         │               │   │
│  │                       └─────────────────┘               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Background Processes                        │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐          │   │
│  │  │ PMON │ │ SMON │ │ DBWR │ │ LGWR │ │ CKPT │ ...      │   │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓ I/O
┌─────────────────────────────────────────────────────────────────┐
│                   ORACLE DATABASE (DISK)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Datafiles   │  │ Control File │  │ Redo Log     │         │
│  │  (Tables,    │  │  (Metadata)  │  │  Files       │         │
│  │   Indexes)   │  │              │  │ (T-Logs)     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ Archived     │  │  Parameter   │  │  Password    │         │
│  │  Logs        │  │   File       │  │   File       │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Detailed Explanation:**

**SGA Components:**

1. **Database Buffer Cache:**
   - Caches data blocks recently read from disk
   - Default block size: 8KB
   - Dirty buffers = changed but not written
   - Clean buffers = unchanged, can be flushed

2. **Shared Pool:**
   - **Library Cache**: Parsed SQL, PL/SQL code
   - **Data Dictionary Cache**: Object definitions
   - **Result Cache**: Query results (11g+)

3. **Redo Log Buffer:**
   - Logs all changes made to database
   - Circular buffer (overwrites when full)
   - LGWR ise disk pe likhta hai

4. **Large Pool:**
   - RMAN backup operations
   - Parallel query processing
   - Java pool (Java programs)

**Background Processes:**

| Process | Full Name | Work |
|---------|-----------|------|
| PMON | Process Monitor | Cleanup failed processes |
| SMON | System Monitor | Instance recovery, space coalescing |
| DBWR | Database Writer | Write dirty blocks to disk |
| LGWR | Log Writer | Write redo logs to disk |
| CKPT | Checkpoint | Update control files, trigger DBWR |
| ARCH | Archiver | Archive redo logs (if enabled) |
| RECO | Recoverer | Distributed transaction recovery |

---

### Q18. Explain the three states of database startup.

**Answer:**

**1. STARTUP NOMOUNT**
```sql
STARTUP NOMOUNT;
```

**What happens:**
- Instance create hota hai (SGA allocated)
- Background processes start hote hain
- Parameter file read hota hai
- Database NOT mounted
- Control file NOT opened

**When to use:**
- Creating new database
- Recreating control files
- Certain backup operations

**Status check:**
```sql
SELECT status FROM v$instance;
-- Output: STARTED
```

---

**2. STARTUP MOUNT**
```sql
STARTUP MOUNT;
-- OR from NOMOUNT: ALTER DATABASE MOUNT;
```

**What happens:**
- Instance + Database mounted
- Control file open hota hai
- Datafiles/redo logs identified
- Database NOT open for users

**When to use:**
- Performing backup/recovery
- Changing database archivelog mode
- Moving datafiles

**Status check:**
```sql
SELECT status FROM v$instance;
-- Output: MOUNTED
```

---

**3. STARTUP OPEN**
```sql
STARTUP;
-- OR from MOUNT: ALTER DATABASE OPEN;
```

**What happens:**
- Full database accessible
- All datafiles opened
- Redo log files accessible
- Users can connect and query

**When to use:**
- Normal database operation
- After maintenance complete

**Status check:**
```sql
SELECT status FROM v$instance;
-- Output: OPEN
```

---

**Startup Flow Diagram:**
```
┌──────────────────┐
│   SHUTDOWN       │
└────────┬─────────┘
         │ STARTUP NOMOUNT
         ↓
┌──────────────────┐
│     STARTED      │ ← Instance created (SGA + Processes)
│    (NOMOUNT)     │   Parameter file read
└────────┬─────────┘
         │ ALTER DATABASE MOUNT
         ↓
┌──────────────────┐
│     MOUNTED      │ ← Control file opened
│                  │   Datafiles/Redo identified
└────────┬─────────┘
         │ ALTER DATABASE OPEN
         ↓
┌──────────────────┐
│      OPEN        │ ← Full access
│                  │   Users can connect
└──────────────────┘
```

---

### Q19. Explain SYS and SYSTEM schemas.

**Answer:**

**SYS Schema:**

| Property | Details |
|----------|---------|
| Created | During database creation |
| Owner | Oracle (internal) |
| Password | Set during installation |
| Contains | Core data dictionary tables/views |
| Privileges | Highest (SYSDBA) |

**Important Objects:**
- V$ views (dynamic performance views)
- Data dictionary tables (OBJ$, USER$, etc.)
- Core packages (DBMS_*, UTL_*)

**Cannot be dropped or renamed!**

```sql
-- Connect as SYS
CONNECT SYS AS SYSDBA
-- or
CONNECT / AS SYSDBA

-- Example: View data dictionary
SELECT table_name FROM dictionary 
WHERE table_name LIKE 'DBA_%';
```

---

**SYSTEM Schema:**

| Property | Details |
|----------|---------|
| Created | During database creation |
| Owner | Oracle (internal) |
| Default password | manager (should change!) |
| Contains | Additional administrative views |
| Used for | DBA tools, SQL*Plus |

**Contains:**
- SQL*Plus tables (PRODUCT_PRIVS)
- Additional views (DBA_*, ALL_*)
- Sample schemas (SCOTT - if installed)

```sql
-- Connect as SYSTEM
CONNECT system
-- Password: manager

-- Access administrative views
SELECT username, account_status 
FROM dba_users;
```

---

**Key Differences:**

| Feature | SYS | SYSTEM |
|---------|-----|--------|
| Data Dictionary | ✅ Core tables | ❌ No |
| Dynamic V$ Views | ✅ Owner | ❌ Uses only |
| SYSDBA Privilege | ✅ Yes | ❌ No |
| Can be dropped | ❌ No | ❌ No |
| Default tablespace | SYSTEM | SYSTEM |

> **Hinglish Tip**: SYS = "Principal" (sab kuch uske paas), SYSTEM = "Office" (administration)

---

## ═══════════════════════════════════════
## PART D: PRACTICAL QUESTIONS
## ═══════════════════════════════════════

### Q20. Write SQL commands to check database instance status.

**Answer:**

```sql
-- 1. Check instance status
SELECT instance_name, status, version, startup_time 
FROM v$instance;

-- 2. Check which processes are running
SELECT paddr, name, description 
FROM v$bgprocess 
WHERE paddr != '00';

-- 3. Check SGA components
SELECT name, bytes/1024/1024 MB 
FROM v$sgastat;

-- 4. Check database status
SELECT name, open_mode, database_role 
FROM v$database;

-- 5. Check datafiles
SELECT file_id, file_name, tablespace_name, bytes/1024/1024 MB 
FROM dba_data_files;

-- 6. Check control files
SELECT name FROM v$controlfile;

-- 7. Check redo logs
SELECT group#, status, member 
FROM v$logfile;

-- 8. Check tablespaces
SELECT tablespace_name, status, contents 
FROM dba_tablespaces;
```

---

## ═══════════════════════════════════════
## QUICK REVISION SUMMARY
## ═══════════════════════════════════════

### Must Remember Points:

1. **Instance vs Database:**
   - Instance = SGA + Background Processes (RAM, temporary)
   - Database = Physical files (Disk, permanent)

2. **SGA Components:**
   - Database Buffer Cache
   - Shared Pool (Library Cache + Dictionary Cache)
   - Redo Log Buffer
   - Large Pool

3. **Background Processes:**
   - PMON (Process Monitor) - Cleanup
   - SMON (System Monitor) - Recovery
   - DBWR (Database Writer) - Write data
   - LGWR (Log Writer) - Write logs
   - CKPT (Checkpoint) - Checkpoint
   - ARCH (Archiver) - Archive logs

4. **Storage Hierarchy:**
   - Tablespace → Segment → Extent → Block

5. **Schemas:**
   - SYS = Data dictionary owner
   - SYSTEM = Administrative tables

6. **Startup Stages:**
   - NOMOUNT → MOUNT → OPEN

7. **Data Dictionary Views:**
   - USER_* = Own objects
   - ALL_* = Accessible objects
   - DBA_* = All objects (DBA priv)

8. **OFA Structure:**
   - /u01 = Oracle software
   - /u02 = Datafiles
   - /u03 = Logs/Control files
   - /u04 = Archive logs

---

## IMPORTANT CONCEPTS DIAGRAM

```
┌─────────────────────────────────────────────────────────────┐
│                    ORACLE ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   MEMORY (Instance)              DISK (Database)            │
│   ═══════════════                ══════════════             │
│                                                              │
│   ┌──────────┐                   ┌──────────┐               │
│   │    SGA   │ ←──────I/O──────→ │Datafiles │               │
│   │          │                   └──────────┘               │
│   │•Buffer   │                   ┌──────────┐               │
│   │•Shared   │ ←──────I/O──────→ │ Redo Logs│               │
│   │•Redo     │                   └──────────┘               │
│   │•Large    │                   ┌──────────┐               │
│   └──────────┘                   │Control   │               │
│   ┌──────────┐                   │  File    │               │
│   │   PGA    │                   └──────────┘               │
│   │(Private) │                                               │
│   └──────────┘                                               │
│   ┌──────────┐                                               │
│   │Processes │                                               │
│   │•PMON     │                                               │
│   │•SMON     │                                               │
│   │•DBWR     │                                               │
│   │•LGWR     │                                               │
│   │•CKPT     │                                               │
│   └──────────┘                                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

**END OF UNIT 1 QUESTION BANK**
**18 Marks | All Topics Covered**

---

*📌 Focus Areas: Instance vs Database (3 marks), SGA components (3 marks), Background processes (3 marks), Data Dictionary (3 marks), Startup stages (2-3 marks)*