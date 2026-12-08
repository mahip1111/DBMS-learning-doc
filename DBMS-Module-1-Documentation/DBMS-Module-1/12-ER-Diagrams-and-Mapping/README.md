# 12. ER Diagrams and ER-to-Relational Mapping

[← Module Home](../README.md)

## 1. From a conceptual design to actual tables

An ER diagram helps us understand the data requirements. But a relational DBMS stores data using relations/tables.

So we need a mapping process: convert entities, attributes and relationships into tables, columns and keys.

## 2. Mapping a strong entity

Rule: Create one table for each strong entity. Its simple attributes become columns. Choose the entity key as the table's primary key.

ER entity:

```text
[STUDENT]
  Roll No (key)
  Name
  Email
```

Relational table:

```sql
CREATE TABLE Student (
    roll_no INT PRIMARY KEY,
    name VARCHAR(80),
    email VARCHAR(120)
);
```

## 3. Composite attributes

A composite attribute is split into its component attributes.

If Address contains street, city and postal code, store those components as separate columns when the application needs them separately.

```sql
CREATE TABLE Student (
    roll_no INT PRIMARY KEY,
    name VARCHAR(80),
    street VARCHAR(100),
    city VARCHAR(60),
    postal_code VARCHAR(12)
);
```

The composite label `Address` itself is generally not stored as one extra column if its components are stored separately.

## 4. Multivalued attributes

A multivalued attribute may have several values for one entity. Create a separate table for it.

Example: a student may have multiple phone numbers.

```sql
CREATE TABLE Student (
    roll_no INT PRIMARY KEY,
    name VARCHAR(80)
);

CREATE TABLE StudentPhone (
    roll_no INT,
    phone_number VARCHAR(20),
    PRIMARY KEY (roll_no, phone_number),
    FOREIGN KEY (roll_no) REFERENCES Student(roll_no)
);
```

Why a separate table? Because one row should not need an unpredictable number of phone-number columns, and we avoid packing multiple values into one cell.

## 5. Derived attributes

A derived attribute is usually calculated when required rather than stored redundantly.

Example: calculate age from date of birth. The exact implementation may use a query, view or application logic.

## 6. Mapping a 1:1 relationship

For a one-to-one relationship, a foreign key can be placed in one of the two participating tables. Choose the side that makes sense for participation and nullability. Add a `UNIQUE` constraint so the foreign key does not create a one-to-many relationship accidentally.

Example: Person and Passport.

```sql
CREATE TABLE Person (
    person_id INT PRIMARY KEY,
    name VARCHAR(80)
);

CREATE TABLE Passport (
    passport_id INT PRIMARY KEY,
    person_id INT UNIQUE,
    FOREIGN KEY (person_id) REFERENCES Person(person_id)
);
```

If every passport must belong to a person, `person_id` should also be `NOT NULL`.

## 7. Mapping a 1:N relationship

Place the primary key of the “one” side as a foreign key in the table on the “many” side.

Example: one Department has many Employees.

```sql
CREATE TABLE Department (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(80)
);

CREATE TABLE Employee (
    employee_id INT PRIMARY KEY,
    name VARCHAR(80),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES Department(department_id)
);
```

Why in Employee? Because many employee rows can contain the same department ID. That represents many employees belonging to one department.

## 8. Mapping an M:N relationship

Create a separate junction (bridge/associative) table. Put the primary keys of both participating entities into it as foreign keys. Often their combination becomes the composite primary key.

Example: Students enroll in Courses.

```sql
CREATE TABLE Student (
    roll_no INT PRIMARY KEY,
    name VARCHAR(80)
);

CREATE TABLE Course (
    course_id INT PRIMARY KEY,
    title VARCHAR(100)
);

CREATE TABLE Enrollment (
    roll_no INT,
    course_id INT,
    enrolled_on DATE,
    PRIMARY KEY (roll_no, course_id),
    FOREIGN KEY (roll_no) REFERENCES Student(roll_no),
    FOREIGN KEY (course_id) REFERENCES Course(course_id)
);
```

The Enrollment table is needed because:
- one student can appear in many enrollment rows;
- one course can appear in many enrollment rows;
- each row connects one student to one course.

## 9. Mapping a weak entity

Include the owner's primary key in the weak entity table. Combine it with the weak entity's partial key to form the primary key.

```sql
CREATE TABLE Employee (
    employee_id INT PRIMARY KEY,
    name VARCHAR(80)
);

CREATE TABLE Dependent (
    employee_id INT,
    dependent_name VARCHAR(80),
    age INT,
    PRIMARY KEY (employee_id, dependent_name),
    FOREIGN KEY (employee_id) REFERENCES Employee(employee_id)
);
```

## 10. Mapping summary

| ER construct | Relational mapping |
|---|---|
| Strong entity | Create a table |
| Simple attribute | Create a column |
| Composite attribute | Store its component attributes |
| Multivalued attribute | Create a separate table |
| Derived attribute | Usually calculate when needed |
| 1:1 relationship | Put FK on one side; enforce uniqueness |
| 1:N relationship | Put FK on the N-side |
| M:N relationship | Create a junction table |
| Weak entity | Table includes owner key + partial key |

## 11. Full mental flow

```mermaid
flowchart TD
    A[ER Diagram] --> B{What are we mapping?}
    B -->|Strong entity| C[Create table]
    B -->|Composite attribute| D[Create component columns]
    B -->|Multivalued attribute| E[Create separate table]
    B -->|1:1 relationship| F[Foreign key + UNIQUE]
    B -->|1:N relationship| G[Foreign key on N-side]
    B -->|M:N relationship| H[Junction table]
    B -->|Weak entity| I[Owner key + partial key]
```

## 12. Common mistakes and traps

- Do not put the foreign key on the “one” side for a normal 1:N mapping; place it on the many side.
- Do not represent an M:N relationship using only one foreign-key column in one of the entity tables.
- Do not forget the `UNIQUE` constraint when a 1:1 mapping is implemented using a foreign key.
- Do not store a multivalued attribute as a comma-separated list in one column when proper relational mapping is required.
- Do not confuse a composite attribute with a composite key.
- For a weak entity, do not forget the owner's key.

## 13. Interview answer

> ER-to-relational mapping converts conceptual entities and relationships into relational tables. Strong entities become tables, simple attributes become columns, composite attributes are split into components, multivalued attributes get separate tables, 1:N relationships use a foreign key on the many side, M:N relationships use a junction table, and weak entities include the owner's key with their partial key.

## 14. Quick revision

```text
1 entity      → 1 table
1:N           → FK on N-side
M:N           → junction table
Multivalued   → separate table
Weak entity   → owner key + partial key
1:1           → FK + UNIQUE
```

## 15. Practice

1. Map Student(roll_no, name) as a table.
2. A person has multiple email addresses. How would you map the multivalued attribute?
3. One department has many employees. Where does the foreign key go?
4. Students enroll in many courses. Why is Enrollment needed?
5. How do you map a weak entity?
6. Why should a 1:1 foreign key be unique?
7. What happens if we put a multivalued phone list in one comma-separated column?

[Back to Module Home](../README.md)
