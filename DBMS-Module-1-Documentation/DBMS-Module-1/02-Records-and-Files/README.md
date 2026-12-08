# 02. Records and Files

[← Module Home](../README.md)

## 1. First understand the smallest pieces

Suppose the college stores this information about one student:

- Roll number: 101
- Name: Asha
- Department: CSE
- CGPA: 8.4

Each individual piece is a **field**. When these related fields are grouped together to describe one student, they form a **record**. When many student records are stored together, they form a **file**.

This gives us a hierarchy:

```text
Field  →  Record  →  File  →  Database
```

## 2. Field

A **field** is one individual item of data or one property in a record.

| Field name | Value |
|---|---|
| Roll number | 101 |
| Name | Asha |
| Department | CSE |
| CGPA | 8.4 |

Think of a field as one labelled box containing one value.

## 3. Record

A **record** is a collection of related fields describing one particular object or person.

```text
STUDENT RECORD
+-------------+----------+
| Roll number | 101      |
| Name        | Asha     |
| Department  | CSE      |
| CGPA        | 8.4      |
+-------------+----------+
```

All four fields together describe one student. That complete unit is one record.

## 4. File

A **file** is a collection of related records.

| Roll number | Name | Department | CGPA |
|---:|---|---|---:|
| 101 | Asha | CSE | 8.4 |
| 102 | Rahul | ECE | 7.9 |
| 103 | Neha | CSE | 9.1 |

The table above represents multiple student records grouped together. In a traditional file-based approach, these records may be stored in a student file.

## 5. Database

A **database** is an organized collection of logically related data, usually containing multiple related tables or data collections.

For a college, we may have:
- Student data
- Course data
- Teacher data
- Enrollment data
- Examination data

These are not unrelated piles. They are connected parts of one college information system.

```mermaid
flowchart TD
    A[College Database]
    A --> B[Student data]
    A --> C[Course data]
    A --> D[Teacher data]
    A --> E[Enrollment data]
    B --> F[Many student records]
    F --> G[Fields: roll, name, department, CGPA]
```

## 6. Real-life analogy: a contact list

Imagine your phone contacts:

- A phone number is one piece of information.
- A person's name and phone number together describe one contact.
- Many contacts form your contact list.
- A larger application may maintain contacts, groups, call history and settings in an organized data store.

The important idea is grouping: individual values become meaningful records, and related records are organized into files or databases.

## 7. Why is this hierarchy useful?

If we only see individual values, we lose context. The value `8.4` alone tells us very little. But `CGPA = 8.4` inside Asha's student record tells us what the value means and whose value it is.

Grouping data makes it understandable and manageable.

## 8. Common mistakes

- A field is not the same as a record.
- A record is not the same as a file.
- A file is not automatically a full database.
- A database is more than a single list; it can contain multiple related data collections.

## 9. Interview answer

> A field stores one data item, such as a student's name. A record groups related fields describing one entity, such as one student's complete details. A file groups related records, and a database organizes related data collections so they can be managed together.

## 10. Quick revision

```text
Field  = one data item
Record = related fields describing one item/entity
File   = collection of related records
Database = organized collection of related data
```

## 11. Practice

1. In a book record, identify four possible fields.
2. If a student has roll number, name and CGPA, what is the record?
3. What is the difference between a file and a database?
4. Arrange field, database, file and record from smallest to largest.

[Next: File System vs DBMS →](../03-File-System-vs-DBMS/README.md)
