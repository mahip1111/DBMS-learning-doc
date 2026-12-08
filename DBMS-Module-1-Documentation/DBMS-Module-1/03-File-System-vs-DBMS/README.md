# 03. File System vs DBMS

[← Module Home](../README.md)

## 1. The problem: storing data is not enough

Imagine a college initially stores everything in separate files:

- `students.txt`
- `fees.xlsx`
- `courses.csv`
- `exams.txt`

This may work when the college is small. But as the amount of data and number of users increase, problems begin to appear.

For example, a student's phone number may be stored in both the student file and the fee file. If it changes in one file but not the other, the college now has two different phone numbers for the same student.

This is the kind of problem a DBMS is designed to manage.

## 2. What is a file system?

A file system is a way the operating system organizes and stores files on storage devices. In a traditional file-processing approach, applications directly manage their own data files.

Each application may have its own format and its own code for reading, updating and searching the data.

## 3. What is a DBMS?

> **A Database Management System (DBMS) is software that allows users and applications to define, create, store, retrieve, update and manage databases.**

Think of a DBMS as a manager between applications and stored data.

```mermaid
flowchart TD
    A[Application / User] --> B[DBMS]
    B --> C[Database]
    B --> D[Rules, access control, transactions]
```

The application asks the DBMS for data. The DBMS handles the database operations according to its rules.

## 4. Why can separate files become difficult?

### A. Data redundancy

Redundancy means unnecessary duplication of the same data.

Example: the same student's address is stored in three different files.

### B. Data inconsistency

If one copy is updated and another is not, the copies disagree.

```text
Student file:  Address = Old Road
Fee file:      Address = New Road
Exam file:     Address = Old Road
```

Which address is correct? The system has become inconsistent.

### C. Difficult data access

Suppose the principal asks: “Show all CSE students whose CGPA is above 8.” If data is scattered across different files, writing a separate program or manually combining data may be required.

### D. Data isolation

Data may be stored in different files and formats. Combining it becomes difficult.

### E. Integrity problems

Integrity means correctness and validity of data. For example, a roll number should not be duplicated if it is supposed to identify one student uniquely.

### F. Security problems

Not every user should be allowed to see or modify every piece of information. A student may view their own marks, while an administrator may have broader permissions.

### G. Concurrent access problems

Many users may try to access or update the same data at the same time. Without proper coordination, updates can conflict.

### H. Backup and recovery problems

If a system crashes during an update, we need a reliable way to recover data and avoid leaving it half-updated.

## 5. How a DBMS helps

A DBMS provides mechanisms for:
- reducing uncontrolled duplication;
- enforcing constraints and integrity rules;
- controlling access through permissions;
- supporting concurrent users;
- managing transactions;
- providing backup and recovery facilities;
- querying related data in a consistent way.

A DBMS does not magically eliminate every possible problem. The database must still be designed and administered properly.

## 6. Comparison

| File-processing approach | DBMS approach |
|---|---|
| Applications manage separate files | DBMS manages the database |
| Duplication can become difficult to control | Centralized design and constraints can reduce duplication |
| Relationships are often handled in application code | Relationships can be represented and managed by the DBMS |
| Security may be scattered across applications | DBMS can provide centralized access control |
| Concurrent updates are harder to coordinate | DBMS provides concurrency-control mechanisms |
| Recovery depends heavily on custom application handling | DBMS provides backup and recovery facilities |

## 7. Practical scenario

A student changes their phone number.

**Separate files:** The college may need to update the number in several files. Missing one creates inconsistent data.

**DBMS:** The student details can be maintained in a central database structure. Other parts of the system can refer to the student record instead of maintaining independent copies.

## 8. Common misconception

**“A DBMS is just a place where data is stored.”**

Not quite. Storage is only one responsibility. A DBMS also manages querying, updates, constraints, security, concurrency and recovery.

## 9. Interview answer

> A file system stores data in files that applications often manage independently. A DBMS provides a controlled environment to define, store, retrieve and manage related data. It helps address problems such as redundancy, inconsistency, data isolation, integrity, security, concurrent access and recovery.

## 10. Quick revision

Remember the main file-system problems:

**R I I I S C R**
- Redundancy
- Inconsistency
- Isolation
- Integrity difficulty
- Security difficulty
- Concurrent-access difficulty
- Recovery difficulty

## 11. Practice questions

1. Explain data redundancy with a college example.
2. How can redundancy cause inconsistency?
3. Why is concurrent access a challenge?
4. Does a DBMS only store data? Explain.
5. Give one situation where a DBMS is more suitable than separate files.

[Next: Three-Level Architecture →](../04-Three-Level-Architecture/README.md)
