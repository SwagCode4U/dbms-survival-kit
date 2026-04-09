# Unit 4: Managing Database Storage

## Overview

This unit covers database storage management, locking, backup/recovery, and performance tuning.

## Topics Covered

- Lock Types (Row-level, Table-level)
- v$lock View & Monitoring
- Latches Implementation
- Deadlock Detection & Avoidance
- Cold Backup (Offline)
- Hot Backup (Online)
- Database Recovery Types
- Performance Tuning Fundamentals

## Key Concepts

### Lock Types

| Lock | Level | Description |
|------|-------|-------------|
| TX | Row | Transaction lock |
| TM | Table | DML operation lock |

**Lock Modes:**
- RS (Row Share) - SELECT FOR UPDATE
- RX (Row Exclusive) - INSERT, UPDATE, DELETE
- S (Share) - LOCK TABLE IN SHARE MODE
- X (Exclusive) - LOCK TABLE IN EXCLUSIVE MODE

### Monitoring Locks

```sql
-- View all locks
SELECT * FROM v$lock;

-- View locked objects
SELECT * FROM v$locked_object;

-- Find blocking sessions
SELECT * FROM v$session 
WHERE blocking_session IS NOT NULL;

-- Kill blocking session
ALTER SYSTEM KILL SESSION 'sid,serial#';
```

### Backup Types

| Type | Description |
|------|-------------|
| Cold Backup | Database down, copy all files |
| Hot Backup | Database up + ARCHIVELOG mode |
| Incremental | Only changed blocks |

### Cold Backup Steps
```sql
SHUTDOWN IMMEDIATE;
-- Copy all datafiles, control files, redo logs
STARTUP;
```

### Hot Backup Steps
```sql
ALTER TABLESPACE users BEGIN BACKUP;
-- Copy datafile
ALTER TABLESPACE users END BACKUP;
ALTER DATABASE BACKUP CONTROLFILE TO '/backup/ctl.bak';
```

### Recovery Types

- **Instance Recovery**: Automatic after crash (SMON)
- **Media Recovery**: Restore + Apply redo logs
- **Complete Recovery**: Restore all files + Apply all logs
- **Incomplete Recovery**: Point-in-time recovery

### Performance Tuning

**Key Areas:**
1. Buffer Cache Hit Ratio (>70%)
2. Library Cache Hit Ratio (>90%)
3. Memory (SGA/PGA)
4. Index usage
5. Query optimization

---

## Quick Reference

```sql
-- Check buffer cache
SELECT 1 - (phy.value / (cur.value + con.value)) * 100 
FROM v$sysstat WHERE...

-- Check top SQL
SELECT sql_text, buffer_gets 
FROM v$sqlarea 
ORDER BY buffer_gets DESC;

-- Tune SGA
ALTER SYSTEM SET sga_target = 500M SCOPE = BOTH;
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