# 05. DBMS Components and Database Languages

[← Module Home](../README.md)

## 1. A DBMS is a system, not a single button

When an application asks for data, several internal responsibilities must be handled: understanding the request, checking permissions, finding the data, managing storage and making sure updates remain correct.

A DBMS contains different components that cooperate to perform these tasks.

## 2. Main components

### A. Query processor

The query processor handles database queries. At a high level, it parses and validates a query, chooses an execution strategy and coordinates its execution.

For example, when we ask for all CSE students, the DBMS must understand the request and determine how to retrieve the matching rows.

### B. Storage manager

The storage manager acts as the bridge between higher-level database operations and the data stored on disk.

It manages how data is organized and accessed in storage.

### C. Transaction manager

A transaction is a logical unit of database work. The transaction manager helps coordinate transactions so that operations behave reliably, especially when many users access the database.

### D. Concurrency-control manager

It coordinates simultaneous operations so that users do not corrupt each other's work.

### E. Recovery manager

It helps restore the database to a consistent state after failures, using recovery information such as logs.

### F. Authorization and integrity management

The DBMS checks whether users are allowed to perform operations and whether data obeys defined constraints.

```mermaid
flowchart TD
    U[User / Application] --> Q[Query Processor]
    Q --> T[Transaction and Concurrency Control]
    T --> S[Storage Manager]
    S --> D[(Database Files)]
    S --> L[(Logs / Recovery Information)]
    Q --> A[Authorization and Integrity Checks]
```

## 3. Database languages

Database languages provide commands for defining, manipulating, querying and controlling data.

### A. DDL — Data Definition Language

DDL is used to define or change database structures.

Examples:
- `CREATE`
- `ALTER`
- `DROP`

```sql
CREATE TABLE Student (
    roll_no INT,
    name VARCHAR(50)
);
```

This defines a table structure.

### B. DML — Data Manipulation Language

DML is used to insert, update and delete data.

Examples:
- `INSERT`
- `UPDATE`
- `DELETE`

```sql
INSERT INTO Student (roll_no, name)
VALUES (101, 'Asha');
```

This adds a row.

### C. DQL — Data Query Language

DQL is commonly used to retrieve data.

Example:
- `SELECT`

```sql
SELECT * FROM Student;
```

### D. DCL — Data Control Language

DCL is used to control permissions.

Examples:
- `GRANT`
- `REVOKE`

### E. TCL — Transaction Control Language

TCL is used to manage transactions.

Examples:
- `COMMIT`
- `ROLLBACK`
- `SAVEPOINT`

## 4. One practical story

Suppose the college creates a Student table and adds a student:

1. `CREATE TABLE` defines the structure — DDL.
2. `INSERT` adds a student — DML.
3. `SELECT` displays students — DQL.
4. `GRANT` gives a user permission — DCL.
5. `COMMIT` confirms a transaction — TCL.

## 5. Quick comparison

| Language | Main purpose | Common commands |
|---|---|---|
| DDL | Define structure | CREATE, ALTER, DROP |
| DML | Change stored rows | INSERT, UPDATE, DELETE |
| DQL | Retrieve data | SELECT |
| DCL | Manage permissions | GRANT, REVOKE |
| TCL | Manage transactions | COMMIT, ROLLBACK, SAVEPOINT |

> **Note:** Some textbooks classify `SELECT` under DML rather than separating DQL. Follow the classification used by your course or instructor.

## 6. Common mistakes

- `DROP` removes a database object; `DELETE` removes rows.
- `SELECT` retrieves data; it does not insert or update it.
- `COMMIT` confirms a transaction; `ROLLBACK` undoes uncommitted work where supported.
- A query processor and storage manager have different responsibilities.

## 7. Interview answer

> A DBMS contains components such as a query processor, storage manager, transaction manager, concurrency-control and recovery mechanisms, and authorization/integrity facilities. Database languages are used for different tasks: DDL defines structures, DML changes data, DQL retrieves data, DCL controls permissions and TCL manages transactions.

## 8. Practice

1. Which component helps interpret and execute a query?
2. Which component is concerned with physical data access?
3. Classify `CREATE`, `INSERT`, `SELECT`, `GRANT` and `COMMIT`.
4. What is the difference between `DELETE` and `DROP`?
5. Why does a DBMS need recovery support?

[Next: Data Association →](../06-Data-Association/README.md)
