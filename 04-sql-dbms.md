# 04 · SQL, DBMS and Data Modeling

**Goal:** design reliable relational tables and query them accurately.

## Learn in order
1. DBMS vs RDBMS: a DBMS manages data; a relational system organizes it through relations, constraints and operations such as joins.
2. DDL: CREATE, ALTER, DROP. DML: INSERT, UPDATE, DELETE. SELECT retrieves rows (often called DQL). DCL manages privileges; TCL manages transactions.
3. Constraints: primary key uniquely identifies a row; foreign key references a candidate key in another or the same table; unique, NOT NULL, CHECK.
4. Queries: WHERE, ORDER BY, DISTINCT, LIMIT, aggregate functions, GROUP BY, HAVING.
5. Joins: inner, left, right/full where supported; understand cardinality and duplicate matches.
6. Subqueries, common table expressions, window functions.
7. Design: normalization, indexes, transactions, isolation, query plans, backup and recovery.
8. Advanced: dimensional modeling, slowly changing dimensions, partitioning, incremental ingestion and database permissions.

## Example — small library database (SQLite)
```sql
PRAGMA foreign_keys = ON;
CREATE TABLE member (
  member_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
CREATE TABLE loan (
  loan_id INTEGER PRIMARY KEY,
  member_id INTEGER NOT NULL REFERENCES member(member_id),
  title TEXT NOT NULL,
  borrowed_on TEXT NOT NULL
);
INSERT INTO member VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO loan VALUES (101,1,'Python Basics','2026-01-01'),
                        (102,1,'SQL Basics','2026-01-02');

SELECT m.name, COUNT(l.loan_id) AS loan_count
FROM member AS m LEFT JOIN loan AS l
ON m.member_id = l.member_id
GROUP BY m.member_id, m.name
ORDER BY m.member_id;
```
Expected: Asha 2, Ravi 0. COUNT(l.loan_id) ignores NULL from unmatched rows; COUNT(*) would incorrectly count Ravi as one. SQLite has distinct SQL dialect behavior; check your production database documentation.

## Advanced concepts
ACID: Atomicity (all-or-nothing), Consistency (valid state according to constraints), Isolation (concurrent transactions controlled by isolation rules), Durability (committed changes survive failures within guarantees). An index can speed lookups but costs storage and write work. Inspect query plans instead of adding indexes blindly.

Normalization reduces update anomalies: represent each fact in an appropriate place. A star schema intentionally denormalizes selected analytics dimensions around a fact table to simplify reporting. SQL injection occurs when untrusted input changes SQL syntax; bind parameters rather than formatting strings.

```python
import sqlite3
with sqlite3.connect(":memory:") as con:
    con.execute("CREATE TABLE people (name TEXT)")
    con.execute("INSERT INTO people VALUES (?)", ("Asha",))
    assert con.execute("SELECT name FROM people WHERE name=?", ("Asha",)).fetchone() == ("Asha",)
```

## Practice
Add a book table and link loans to book IDs. Find overdue loans; report monthly loan counts. Practice ROW_NUMBER and rolling sums with windows. Write a transaction for a simulated transfer and deliberately roll it back on validation failure. Compare query plans with and without an index.

**Interview tip:** Explain WHERE vs HAVING using the example: WHERE filters rows before groups are formed; HAVING filters groups after aggregation.

- [SQLite language](https://sqlite.org/lang.html)
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [MySQL Reference Manual](https://dev.mysql.com/doc/)
