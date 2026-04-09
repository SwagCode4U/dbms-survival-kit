# Unit 4: Practice Questions - Database Storage Management

---

## 📋 EXAM 2024 & 2025 - One Mark Questions

### April 2024 (Direct Answers):
1. **PCTINCREASE** → Percentage by which tablespace autoextends
2. **Modes of Latch request** → Willing to Wait, Nowait
3. **Which SQL statement is used to lock selected rows manually?** → `SELECT ... FOR UPDATE`
4. **TABLESPACE** → Logical storage unit containing datafiles

### April 2025 (Direct Answers):
1. **What is PCTINCREASE?** → % growth when tablespace autoextends
2. **Which SQL statement is used to lock table manually?** → `LOCK TABLE IN EXCLUSIVE MODE`
3. **What is role?** → Named group of privileges
4. **Modes of Latch request** → Willing to Wait, Nowait
5. **List out principles of performance tuning** → ROI-based approach
6. **Latches are acquired by** → Oracle (not OS)

---

## Multiple Choice Questions

### Q1. What is a lock in Oracle?
- A) A backup type
- B) Mechanism to control concurrent access ✅
- C) A memory structure
- D) Error condition

### Q2. Which lock mode allows other transactions to read but not modify?
- A) SHARE
- B) EXCLUSIVE ✅
- C) UPDATE
- D) NO LOCK

### Q3. What is a latch in Oracle?
- A) Type of lock for tables
- B) Low-level memory lock ✅
- C) Database backup type
- D) Query optimizer

### Q4. Which is NOT a type of database backup?
- A) Cold Backup
- B) Hot Backup
- C) Warm Backup ✅
- D) Incremental Backup

### Q5. Which view shows lock information?
- A) V$LOCK ✅
- B) V$SESSION
- C) V$PROCESS
- D) DBA_TABLES

---

## Short Answer Questions

### Q6. Explain Cold backup (Exam 2024 & 2025 - 5 marks)

**Answer:**
- Database must be shutdown (offline backup)
- All datafiles, control files, redo logs copied
- Simple but requires downtime

```sql
-- Steps:
1. SHUTDOWN IMMEDIATE;

2. Copy all files:
   cp /u02/oradata/ORCL/*.dbf /backup/
   cp /u03/oradata/ORCL/*.ctl /backup/
   cp /u03/oradata/ORCL/*.log /backup/

3. STARTUP;
```

| Cold Backup | Hot Backup |
|-------------|------------|
| Database down | Database up + ARCHIVELOG |
| Simple process | Complex |
| No downtime allowed | 24/7 systems |

### Q7. What are types of recovery? Explain any one in detail (Exam 2024 - 5 marks)

**Answer:**

**Types of Recovery:**
1. **Instance Recovery**: Automatic after crash (SMON uses redo logs)
2. **Media Recovery**: Restore from backup + apply redo logs
3. **Complete Recovery**: Restore all files + apply all logs
4. **Incomplete Recovery**: Point-in-time recovery (using backup)

**Complete Recovery (Detailed):**
```sql
-- Steps:
1. SHUTDOWN ABORT;

2. STARTUP MOUNT;

3. RESTORE DATABASE;

4. RECOVER DATABASE;

5. ALTER DATABASE OPEN;
```

**Point-in-time Recovery:**
```sql
-- Using time-based
RECOVER DATABASE UNTIL TIME '2024-04-01 10:00:00';
ALTER DATABASE OPEN RESETLOGS;
```

### Q8. Explain performance tuning principles (Exam 2024 & 2025 - 5 marks)

**Answer:**

**ROI-Based Approach (Priority Order):**
1. **High Impact** (Do First):
   - Application Design (SQL, Indexes)
   - SGA Sizing (Buffer Cache, Shared Pool)
   
2. **Medium Impact**:
   - Query optimization
   - Index tuning
   
3. **Lower Impact**:
   - OS tuning
   - Disk I/O

**Tuning Goals:**
- Improve response time
- Increase throughput
- Reduce resource usage
- Handle more users

```sql
-- Check Buffer Cache Hit Ratio
SELECT 1 - (phy.value / (cur.value + con.value)) * 100 
FROM v$sysstat WHERE...;

-- Should be > 70%

-- Check Library Cache
SELECT (1 - SUM(reloads) / SUM(pins)) * 100 
FROM v$librarycache;
-- Should be > 90%
```

---

## Additional Topics

### Q9. Lock Selected Rows Manually

**Answer:**
```sql
-- Lock specific rows
SELECT * FROM employees 
WHERE dept_id = 10
FOR UPDATE;

-- With NOWAIT (don't wait)
SELECT * FROM employees 
WHERE emp_id = 100
FOR UPDATE NOWAIT;
```

### Q10. What is Role?

**Answer:**
- Named group of privileges
- Easy privilege management

```sql
-- Create role
CREATE ROLE manager_role;

-- Grant privileges
GRANT SELECT, INSERT, UPDATE ON employees TO manager_role;

-- Grant role to user
GRANT manager_role TO john;
```

### Q11. PCTINCREASE

**Answer:**
- Parameter in tablespace that specifies autoextension growth percentage
- Default: 0 (no autoextension)
- Example: If set to 50, next extent grows by 50%

```sql
-- Create tablespace with PCTINCREASE
CREATE TABLESPACE users 
DATAFILE '/u02/oradata/users01.dbf' SIZE 100M
AUTOEXTEND ON NEXT 10M MAXSIZE 500M
PCTINCREASE 50;
```

---

## True/False Quick Reference

| Statement | Answer |
|-----------|--------|
| Cold backup requires database down | ✅ True |
| Hot backup requires ARCHIVELOG mode | ✅ True |
| Latches acquired by Oracle | ✅ True |
| Latches acquired by OS | ❌ False |
| Latch request modes: Willing to Wait | ✅ True |
| Lower time is better in tuning | ✅ True |

---

## v$lock Queries

```sql
-- View all locks
SELECT sid, type, lmode, block FROM v$lock;

-- View locked objects
SELECT * FROM v$locked_object;

-- Kill blocking session
ALTER SYSTEM KILL SESSION 'sid,serial#';
```

---

*For detailed answers, see Unit4_Managing_Database_Storage.md*