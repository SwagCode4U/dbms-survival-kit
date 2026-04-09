# DBMS Survival Kit - Setup Guide

## Prerequisites

To get the most out of this study guide, you should have:

- Basic knowledge of databases
- Access to Oracle Database (10g/11g/12c/19c)
- SQL*Plus or SQL Developer installed

## Recommended Setup

### Option 1: Oracle Database (Recommended)

1. **Install Oracle Database**
   - Download from: https://www.oracle.com/database/technologies/
   - Use Oracle Express Edition (free) for learning

2. **Connect to Database**
   ```bash
   sqlplus / as sysdba
   # or
   sqlplus username/password@connection_string
   ```

3. **Practice SQL Examples**
   - Run the SQL examples in each unit
   - Experiment with different queries

### Option 2: Online Oracle Database

If you don't have Oracle installed, use:
- Oracle Live SQL: https://livesql.oracle.com/
- Oracle Free Tier: https://www.oracle.com/cloud/free/

## File Structure

```
dbms-survival-kit/
├── Unit-1/          # Oracle Instance Architecture
├── Unit-2/          # SQL Plus & PL/SQL
├── Unit-3/          # Import/Export & SQL*Loader
├── Unit-4/          # Database Storage Management
├── Bonus/           # Cheat sheets & extra questions
└── README.md        # Main guide
```

## Quick Start

1. Clone this repository
2. Start with Unit 1
3. Read theory and practice SQL
4. Solve practice questions
5. Use cheat sheet for revision

## Practice Environment

Set up your practice environment:

```sql
-- Create test user
CREATE USER test IDENTIFIED BY test123;
GRANT CONNECT, RESOURCE TO test;

-- Create sample tables
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(50),
    salary NUMBER,
    dept_id NUMBER
);

INSERT INTO employees VALUES (1, 'John', 50000, 10);
INSERT INTO employees VALUES (2, 'Alice', 60000, 20);
COMMIT;
```

## Tips for Success

1. **Practice Daily**: Spend 30-60 minutes daily
2. **Execute SQL**: Don't just read, run the queries
3. **Take Notes**: Write your observations
4. **Revise Weekly**: Review previous topics

---

**Happy Learning!** 🚀
