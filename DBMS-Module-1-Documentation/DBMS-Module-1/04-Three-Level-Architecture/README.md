# 04. Three-Level Architecture of DBMS

[← Module Home](../README.md)

## 1. Why do we need different levels?

Imagine a student using a college portal. The student sees their name, courses and marks. They do not need to know how the data is physically stored on an SSD, how database pages are arranged, or how indexes are maintained.

At the same time, a database administrator may need to manage storage and performance.

Different people need different views of the same database. The three-level architecture separates these concerns.

## 2. The three levels

The ANSI/SPARC three-schema architecture describes three levels:

1. **External level** — the user/application view.
2. **Conceptual level** — the overall logical structure of the database.
3. **Internal level** — how data is physically stored.

```mermaid
flowchart TD
    A[External Level: User Views]
    B[Conceptual Level: Complete Logical Design]
    C[Internal Level: Physical Storage]
    A --> B
    B --> C
    C --> D[Stored Data]
```

## 3. External level — what a user sees

The external level describes a particular user's view of the database.

Example:
- A student sees their own profile, courses and marks.
- A teacher sees students enrolled in their courses.
- The accounts office sees fee information.

These are different views of the same underlying database.

**Analogy:** In a college, a student, teacher and accountant look at the same institution, but each sees the information relevant to their work.

## 4. Conceptual level — what the whole database contains

The conceptual level describes the complete logical structure:
- what entities exist;
- what attributes they have;
- how entities are related;
- what constraints apply.

For example, it may describe Student, Course, Teacher and Enrollment, along with their relationships.

It does not focus on the exact disk blocks used to store the records.

## 5. Internal level — how data is stored

The internal level describes physical storage details, such as:
- file organization;
- record placement;
- indexes and access paths;
- storage blocks and pages.

**Analogy:** A library visitor sees books arranged by category. The library's internal system knows the exact shelf, rack and inventory location.

## 6. Put the levels together

| Level | Main question | Example |
|---|---|---|
| External | What does this user need to see? | Student sees their own marks |
| Conceptual | What is the logical structure of the whole database? | Student, Course, Enrollment |
| Internal | How is the data physically stored? | Files, pages, indexes |

## 7. Data independence

The separation between levels supports **data independence**.

> **Data independence is the ability to change the schema at one level without requiring changes at the next higher level, provided the mappings and user requirements remain valid.**

There are two main kinds.

### A. Physical data independence

The ability to change the internal schema without changing the conceptual schema or application views.

Example:
- The DBA adds an index to speed up searching.
- The logical Student structure remains the same.
- The application can continue asking for student data in the same way.

```text
Before: Student data stored without an index
                 ↓
Change internal storage: add an index
                 ↓
After: Faster access; logical design unchanged
```

### B. Logical data independence

The ability to change the conceptual schema without requiring changes to all external views or application programs.

Example:
- The database adds a new attribute such as `alternate_email`.
- Existing student views that do not use this attribute may continue working unchanged.

Logical data independence is generally harder to achieve than physical data independence because logical changes can affect user views and application assumptions.

## 8. Common confusion

| Physical data independence | Logical data independence |
|---|---|
| Internal schema changes | Conceptual schema changes |
| Storage details change | Logical structure changes |
| Example: add an index or change file organization | Example: add a logical attribute while preserving existing views |
| Usually easier | Usually harder |

## 9. Interview answer

> The three-level architecture separates a database into external, conceptual and internal levels. The external level provides user-specific views, the conceptual level describes the complete logical database, and the internal level describes physical storage. This separation helps achieve logical and physical data independence.

## 10. Quick revision

```text
External   = user view
Conceptual = complete logical design
Internal   = physical storage
```

- Physical independence: internal changes should not affect conceptual structure.
- Logical independence: conceptual changes should not unnecessarily affect external views.

## 11. Practice

1. Which level describes indexes and storage blocks?
2. Which level describes the overall entities and relationships?
3. A student sees only their marks. Which level is involved?
4. Adding an index without changing the logical tables is which type of independence?
5. Why is logical data independence harder?

[Next: DBMS Components and Languages →](../05-DBMS-Components-and-Languages/README.md)
