# Unit 1: The Oracle Instance Architecture

## Overview

This unit covers the fundamental concepts of Oracle Instance Architecture, which is essential for understanding how Oracle databases work.

## Topics Covered

- Oracle Instance vs Database
- SGA (System Global Area) Components
- Background Processes
- Memory Structures
- Data Dictionary
- Storage Hierarchy
- Database Creation
- OFA (Optimal Flexible Architecture)
- Startup Modes

## Key Concepts

### Oracle Instance vs Database

| Instance | Database |
|----------|----------|
| SGA + Background Processes (RAM) | Physical Files (Disk) |
| Temporary | Permanent |
| Can start without database | Cannot work without instance |

### SGA Components

- **Buffer Cache**: Caches data blocks
- **Shared Pool**: SQL + Dictionary cache
- **Redo Log Buffer**: Logs changes
- **Large Pool**: RMAN, Parallel queries

### Background Processes (记忆: P S D L C A)

- **P**MON - Process Monitor (cleanup)
- **S**MON - System Monitor (recovery)
- **D**BWR - Database Writer
- **L**GWR - Log Writer
- **C**KPT - Checkpoint
- **A**RCH - Archiver

### Startup Stages

```
SHUTDOWN → NOMOUNT → MOUNT → OPEN
```

## Quick Reference Commands

```sql
-- Check instance status
SELECT * FROM v$instance;

-- Check SGA
SELECT * FROM v$sgastat;

-- Check background processes
SELECT * FROM v$bgprocess;

-- Check data dictionary
SELECT * FROM dictionary;
```

---

## 📝 Practice Questions

See `questions/questions.md` for detailed practice questions with answers.

---

## 🔗 External Resources

📚 **[DBMS Survival Kit - Complete Guide](https://github.com/SwagCode4U/dbms-survival-kit)**

---

## 🙏 Credits

**Made with ❤️ by [@mit](https://github.com/SwagCode4U)**