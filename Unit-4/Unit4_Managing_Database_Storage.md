# 🎯 UNIT 4: Managing Database Storage
## Question Bank with Hinglish Explanations | 17 Marks

---

## ═══════════════════════════════════════
## PART A: MULTIPLE CHOICE QUESTIONS (MCQs)
## ═══════════════════════════════════════

### Q1. What is a lock in Oracle?
- A) A backup type
- B) Mechanism to control concurrent access ✅
- C) A memory structure
- D) Error condition

> **Explanation / Samjho:**
> Locks database objects ko protect karte hain jab multiple users simultaneously access karte hain. Ye data consistency ensure karte hain.
> // Real life: Room ka door lock - ek baar lock, doosra wait kare

---

### Q2. Which lock mode allows other transactions to read but not modify?
- A) SHARE
- B) EXCLUSIVE ✅
- C) UPDATE
- D) NO LOCK

> **Explanation / Samjho:**
> - **EXCLUSIVE (X)**: Sirf ek transaction modify kar sakta hai, baar read bhi nahi kar sakte
> - **SHARE (S)**: Multiple transactions read kar sakte hain, modify nahi
> // Exclusive = "Private meeting", Share = "Public meeting"

---

### Q3. What is a latch in Oracle?
- A) Type of lock for tables
- B) Low-level memory lock ✅
- C) Database backup type
- D) Query optimizer

> **Explanation / Samjho:**
> Latches light-weight memory locks hain jo memory structures protect karte hain. Ye faster hain than locks but not as sophisticated.
> // Latch = "Quick lock for memory" (like CPU cache protection)

---

### Q4. Which is NOT a type of database backup?
- A) Cold Backup
- B) Hot Backup
- C) Warm Backup ✅
- D) Incremental Backup

> **Explanation / Samjho:**
> - **Cold Backup (Offline)**: Database down hone pay
> - **Hot Backup (Online)**: Database running hone pay
> - **Incremental Backup**: Sirf changes backup honge
> Warm backup is not a standard term.

---

### Q5. What is full backup?
- A) Backup of all datafiles only
- B) Backup of all database files ✅
- C) Backup of only schema
- D) Backup of only indexes

> **Explanation / Samjho:**
> Full backup mein saare datafiles, control file, aur spfile include hote hain. Ye complete database ka snapshot hai.

---

### Q6. Which view shows lock information?
- A) V$LOCK ✅
- B) V$SESSION
- C) V$PROCESS
- D) DBA_TABLES

> **Explanation / Samjho:**
> V$LOCK view current locks display karta hai - konsa session, konsa object, lock mode kya hai.
> ```sql
> SELECT * FROM v$lock;
> ```

---

### Q7. What is incremental backup?
- A) Full backup
- B) Backup of only changed blocks ✅
- C) Backup of only tables
- D) No backup

> **Explanation / Samjho:**
> Incremental backup sirf un blocks ko backup karta hai jo last backup se change hue hain. Fast hai but restore ke liye chain chahiye.
> // Incremental = "Sirf naye changes"

---

### Q8. What is the purpose of Redo Logs?
- A) Store query results
- B) Record changes for recovery ✅
- C) Store indexes
- D) Backup control files

> **Explanation / Samjho:**
> Redo logs (online aur archived) saare changes record karte hain. Crash hone pe inhe use karke database recover kiya jata hai.
> // Redo log = "Daily diary" (sab kuch likha jata hai)

---

### Q9. Which is NOT a tuning goal?
- A) Improve performance
- B) Reduce resource usage
- C) Increase users
- D) Improve response time ✅

> **Goal**: Improve performance, reduce resource usage, improve response time. Increasing users is not a goal, it's a result.

---

### Q10. What is fragmentation in database?
- A) Data corruption
- B) Scattered free space ✅
- C) Index failure
- D) User error

> **Explanation / Samjho:**
> Fragmentation tab hota hai jab extents delete hone ke baad free space scattered rehta hai aur new extents ke liye use nahi kar paye. Space wastage hota hai.
> // Fragmentation = "Toya-tuya parking" (sirf chhote vehicles aa sakte hain)

---

## ═══════════════════════════════════════
## PART B: SHORT ANSWER QUESTIONS (2-3 Marks)
## ═══════════════════════════════════════

### Q11. Explain types of locks in Oracle.

**Answer:**

**Row-Level Locks (TX):**
- Row ko lock karta hai jab update/delete hota hai
- Other users same row update nahi kar sakte
- Automatic, released on commit/rollback

```sql
-- Automatic lock when updating
UPDATE employees SET salary = salary * 1.1 WHERE emp_id = 100;
-- Other session trying same row will wait
```

**Table-Level Locks (TM):**
- Poora table lock hota hai
- DDL operations ke liye
- Prevent table structure changes during DML

| Lock Mode | Description |
|---------|-----------|
| RS (Row Share) | SELECT ... FOR UPDATE |
| RX (Row Exclusive) | INSERT, UPDATE, DELETE |
| S (Share) | Lock for reading |
| SRX (Share Row Exclusive) | Subquery for update |
| X (Exclusive) | Lock for modification |

---

**Deadlock:**
- Two or more sessions waiting for each other
- Oracle detects and resolves automatically
```sql
-- Error: ORA-00060: deadlock detected
```

---

### Q12. Explain v$lock view and monitoring locks.

**Answer:**

**V$LOCK Structure:**
```sql
SELECT
  sid,        -- Session ID
  id1,        -- Object ID
  lmode,      -- Lock mode (0=None, 1=Null, 2=RS, 3=RX, 4=S, 5=SRX, 6=X)
  request,    -- Requested lock mode
  block      -- Is blocking others?
FROM v$lock;
```

**Common Query for Locks:**
```sql
-- Find blocking sessions
SELECT
  a.username,
  a.sid,
  b.object_name,
  c.username AS blocked_by
FROM v$lock a
JOIN dba_objects b ON a.id1 = b.object_id
JOIN v$lock c ON a.sid = c.sid AND c.block > 0;

-- Find locked objects
SELECT
  object_name,
  object_type,
  session_id,
  oracle_username,
  process
FROM v$locked_object;

-- Find waiters
SELECT
  blocking_session,
  sid,
  wait_class,
  seconds_in_wait
FROM v$session
WHERE blocking_session IS NOT NULL;
```

---

### Q13. Explain implementing locks with latches.

**Answer:**

**Latch = Lightweight lock for memory structures**

**Why Latches?**
- Protect SGA memory structures
- Very fast (no queuing)
- Short duration
- Example: Buffer cache, shared pool

**Types of Latches:**
| Latch | Purpose |
|-------|--------|
| Cache Buffer LRU | Buffer chain access |
| Shared Pool | SQL parsing |
| Row Cache | Data dictionary |
| Redo Allocation | Redo buffer |

**Checking Latches:**
```sql
-- Get latch information
SELECT latch#, name, gets, misses, sleeps
FROM v$latch
WHERE sleeps > 0
ORDER BY sleeps DESC;

-- Check specific latch
SELECT * FROM v$latchname WHERE name LIKE '%cache%';
```

---

### Q14. Explain avoiding locks and possible solutions.

**Answer:**

**Solutions:**

**1. Proper Transaction Design:**
```sql
-- Always access in same order
-- Bad:
UPDATE table1 WHERE id = 1;
UPDATE table2 WHERE id = 1;

-- Good:
UPDATE table1 WHERE id = 1;
COMMIT;
UPDATE table2 WHERE id = 1;
```

**2. Use Appropriate Isolation:**
```sql
-- Use READ COMMITTED (default)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- For consistency:
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**3. Short Transactions:**
```sql
-- Don't hold locks long
BEGIN
  -- Update immediately
  COMMIT;
END;
```

**4. Use FOR UPDATE with NOWAIT:**
```sql
SELECT * FROM employees
WHERE emp_id = 100
FOR UPDATE NOWAIT;
-- Returns error if locked
```

**5. Index for Frequently Queried Columns:**
```sql
CREATE INDEX idx_emp_dept ON employees(dept_id);
```

---

## ═══════════════════════════════════════
## PART C: BACKUP AND RECOVERY
## ═══════════════════════════════════════

### Q15. Explain types of Backup.

**Answer:**

```
┌──────────────────────────────────────────────────┐
│              DATABASE BACKUP TYPES                │
├──────────────────────────────────────────────────┤
│                                                   │
│  1. PHYSICAL BACKUP                               │
│     ├── Cold Backup (Offline)                      │
│     │   • Database down                       │
│     │   • Copy all files                  │
│     │   • Simple but downtime           │
│     │                                   │
│     └── Hot Backup (Online)                     │
│         • Database open/archivelog             │
│         • Tablespace level backup           │
│         • No downtime                      │
│                                                   │
│  2. LOGICAL BACKUP                              │
│     ├── EXPORT/IMPORT                         │
│     │   • Schema/table level            │
│     │   • Cross-platform               │
│     │                                 │
│     └── Data Pump (10g+)                      │
│         • Faster than EXPORT               │
│         • Parallel options            │
│                                                   │
│  3. INCREMENTAL BACKUP                        │
│     └── Only changed blocks since last backup       │
│         • Fast backup                       │
│         • Requires chain for restore        │
│                                                   │
└──────────────────────────────────────────────────┘
```

**Cold Backup Steps:**
```bash
# 1. Shutdown database
sqlplus / as sysdba
SHUTDOWN IMMEDIATE;

# 2. Copy all datafiles, control files, redo logs
cp /u02/oradata/ORCL/*.dbf /backup/
cp /u03/oradata/ORCL/*.ctl /backup/
cp /u03/oradata/ORCL/*.log /backup/

# 3. Start database
STARTUP;
```

**Hot Backup Steps:**
```sql
-- 1. Begin tablespace backup
ALTER TABLESPACE users BEGIN BACKUP;

-- 2. Copy datafile
HOST COPY /u02/oradata/ORCL/users01.dbf /backup/

-- 3. End tablespace backup
ALTER TABLESPACE users END BACKUP;

-- Repeat for all tablespaces
```

---

### Q16. Explain Database Backup in offline and online mode.

**Answer:**

**Offline Backup (Cold):**

| Advantages | Disadvantages |
|------------|--------------|
| Simple process | Database downtime |
| Complete backup | Can't do partial |
| Easy to restore | Not for 24/7 systems |

**Process:**
```sql
SHUTDOWN IMMEDIATE;
-- Copy all files
STARTUP;
```

---

**Online Backup (Hot):**

| Advantages | Disadvantages |
|------------|--------------|
| No downtime | Need ARCHIVELOG mode |
| 24/7 operation | More complex |
| Partial backup | More disk space |

**Requirements:**
- Database in ARCHIVELOG mode
- All tablespaces backed up

**Process:**
```sql
-- Begin backup for each tablespace
ALTER TABLESPACE system BEGIN BACKUP;
HOST cp /u02/oradata/ORCL/system01.dbf /backup/
ALTER TABLESPACE system END BACKUP;

-- Also backup control file
ALTER DATABASE BACKUP CONTROLFILE TO '/backup/control.bak';
```

---

### Q17. Explain Database Recovery.

**Answer:**

**Recovery Types:**

**1. Instance Recovery:**
- Automatic after crash
- SMON uses redo logs
- Roll forward + rollback

**2. Media Recovery (Datafile/tablespace):**
```sql
-- Offline affected datafile
ALTER DATABASE DATAFILE '/u02/oradata/ORCL/users01.dbf' OFFLINE;

-- Restore from backup
HOST cp /backup/users01.dbf /u02/oradata/ORCL/

-- Recover
RECOVER DATAFILE '/u02/oradata/ORCL/users01.dbf';

-- Online
ALTER DATABASE DATAFILE '/u02/oradata/ORCL/users01.dbf' ONLINE;
```

**3. Complete Recovery:**
```sql
-- Shutdown
SHUTDOWN ABORT;

-- Mount database
STARTUP MOUNT;

-- Restore files
RESTORE DATABASE;

-- Recover
RECOVER DATABASE;

-- Open
ALTER DATABASE OPEN;
```

**4. Incomplete Recovery (Time-based):**
```sql
-- Using backup controlfile
RESTORE CONTROLFILE UNTIL TIME 'TO_DATE(''2024-01-15 10:00:00'',''YYYY-MM-DD HH24:MI:SS'')';
RECOVER DATABASE USING BACKUP CONTROLFILE UNTIL TIME '...';

-- Open with resetlogs
ALTER DATABASE OPEN RESETLOGS;
```

---

## PART D: PERFORMANCE TUNING

### Q18. Explain Performance Tuning Fundamentals.

**Answer:**

**Why Tune?**
- Improve response time
- Increase throughput
- Reduce resource usage
- Handle more users

---

**Tuning Goals:**
```
┌─────────────────────────────────────────────┐
│         TUNING GOALS                       │
├─────────────────────────────────────────────┤
│                                             │
│ 1. RESPONSE TIME                            │
│    • User waiting reduced                 │
│    • Faster queries                     │
│                                     │
│ 2. THROUGHPUT                            │
│    • More transactions per hour          │
│    • Better resource utilization       │
│                                     │
│ 3. RESOURCE USAGE                         │
│    • CPU, Memory, I/O optimization   │
│    • Cost-effective                  │
│                                     │
│ 4. SCALABILITY                        │
│    • Handle growth                  │
│    • Support more users              │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Q19. Explain Tuning Principles ROI Strategy.

**Answer:**

**ROI-Based Tuning Approach:**

```
Priority 1: HIGH IMPACT (Do First)
├── Application Design
│   • Good SQL statements
│   • Proper indexing
│   • Schema normalization
├── Database Configuration
│   • SGA sizing
│   • Buffer cache
└── Memory Tuning

Priority 2: MEDIUM IMPACT
├── SQL Tuning
│   • Query optimization
│   • Execution plans
├── Index Tuning
│   • Add missing indexes
│   • Remove unused indexes

Priority 3: LOWER IMPACT
├── OS Tuning
├── Disk I/O Tuning
└── Further optimizations
```

**Return on Investment Strategy:**

1. **Identify biggest bottleneck**
2. **Measure current performance**
3. **Make changes**
4. **Measure again**
5. **Calculate ROI**

**Areas to Tune:**

| Area | Impact |
|------|-------|
| Application Design | High |
| Buffer Cache | High |
| Shared Pool | High |
| SQL & Indexes | Medium |
| Sorting | Medium |
| Disk I/O | Low |

---

### Q20. Examples of Tuning Queries.

**Answer:**

**1. Check Buffer Cache Hit Ratio:**
```sql
-- Should be > 70% for good performance
SELECT
  1 - (phy.value / (cur.value + con.value)) * 100 AS hit_ratio
FROM v$sysstat cur, v$sysstat con, v$sysstat phy
WHERE cur.name = 'db block gets'
  AND con.name = 'consistent gets'
  AND phy.name = 'physical reads';
```

**2. Check Library Cache Hit Ratio:**
```sql
-- Should be > 90%
SELECT
  SUM(pins) AS pins,
  SUM(reloads) AS reloads,
  (1 - SUM(reloads) / SUM(pins)) * 100 AS hit_ratio
FROM v$librarycache;
```

**3. Check Top SQL by Buffer Gets:**
```sql
SELECT sql_text, buffer_gets, executions
FROM v$sqlarea
ORDER BY buffer_gets DESC
FETCH FIRST 10 ROWS ONLY;
```

**4. Find Missing Indexes:**
```sql
SELECT tables.table_name, columns.column_name
FROM dba_tables tables
JOIN dba_tab_columns columns
  ON tables.owner = columns.owner
  AND tables.table_name = columns.table_name
WHERE columns.column_name IN ('DEPT_ID', 'SALARY')
  AND tables.owner = 'SCOTT';
```

**5. Check Unused Indexes:**
```sql
SELECT object_name, scans
FROM v$object_usage
WHERE scans = 0;
```

---

## QUICK REVISION SUMMARY

### Must Remember Points:

**Locks:**
- Row-level locks (TX)
- Table-level locks (TM)
- Deadlock detection automatic
- V$LOCK view for monitoring

**Backup Types:**
- Cold/Offline = Database down
- Hot/Online = Database up + ARCHIVELOG
- Incremental = Changed blocks only

**Recovery:**
- Instance recovery automatic
- Media recovery = Restore + Recover
- Complete vs Incomplete

**Tuning:**
- High impact: First do application design
- Measure before/after
- ROI-based approach

---

## IMPORTANT VIEWS

### Lock Monitoring:
```sql
-- All locks
SELECT * FROM v$lock;

-- Locked objects
SELECT * FROM v$locked_object;

-- Blocking sessions
SELECT * FROM dba_blockers;
```

### Performance:
```sql
-- Buffer cache
SELECT * FROM v$sgastat WHERE name LIKE '%buffer%';

-- Library cache
SELECT * FROM v$librarycache;

-- System stats
SELECT * FROM v$sysstat;
```

### Backup/Recovery:
```sql
-- RMAN backups
SELECT * FROM v$rman_backup_job_details;

--Archived logs
SELECT * FROM v$archived_log;
```

---

## PRACTICAL COMMANDS

### Lock a Row:
```sql
SELECT * FROM employees WHERE emp_id = 100 FOR UPDATE;
```

### Check Locks:
```sql
SELECT sid, type, lmode, request FROM v$lock WHERE sid = (SELECT sid FROM v$session WHERE username = 'SCOTT');
```

### Kill Blocking Session:
```sql
ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;
```

### Tune SGA:
```sql
ALTER SYSTEM SET sga_target = 500M SCOPE = BOTH;
ALTER SYSTEM SET shared_pool_size = 100M SCOPE = BOTH;
```

---

**END OF UNIT 4 QUESTION BANK**
**17 Marks | All Topics Covered**

---

*📌 Focus Areas: Locks (3 marks), v$lock view (2 marks), Backup types (3 marks), Offline/Online backup (2 marks), Recovery (3 marks), Performance tuning (2-3 marks)*