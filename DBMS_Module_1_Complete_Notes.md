# DBMS Module 1 --- Complete Notes

> Beginner-friendly notes for college exams and placement interviews.\
> The explanations follow the topics we studied, with the logic behind
> each concept, practical examples, interview questions, and a quick
> revision sheet.

------------------------------------------------------------------------

## Table of Contents

1.  [Quick Revision Cheat Sheet](#1-quick-revision-cheat-sheet)
2.  [Data Modeling for a Database](#2-data-modeling-for-a-database)
3.  [Records and Files](#3-records-and-files)
4.  [File System vs DBMS](#4-file-system-vs-dbms)
5.  [Three-Level Architecture of
    DBMS](#5-three-level-architecture-of-dbms)
6.  [Components of DBMS](#6-components-of-dbms)
7.  [Data Association and Relationship
    Types](#7-data-association-and-relationship-types)
8.  [Classification of Data Models](#8-classification-of-data-models)
9.  [ER Model: Entity, Attribute and
    Relationship](#9-er-model-entity-attribute-and-relationship)
10. [Types of Attributes](#10-types-of-attributes)
11. [Cardinality and Participation
    Constraints](#11-cardinality-and-participation-constraints)
12. [Strong Entity and Weak Entity](#12-strong-entity-and-weak-entity)
13. [Keys in DBMS](#13-keys-in-dbms)
14. [ER Constraints](#14-er-constraints)
15. [ER Diagram to Relational Model
    Mapping](#15-er-diagram-to-relational-model-mapping)
16. [Important Interview Questions with
    Answers](#16-important-interview-questions-with-answers)
17. [Final One-Page Revision](#17-final-one-page-revision)

------------------------------------------------------------------------

# 1. Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Topic                               Remember this
  ----------------------------------- -----------------------------------
  Data Modeling                       Planning/designing the database
                                      before implementation

  Entity                              Real-world object about which data
                                      is stored

  Attribute                           Property of an entity

  Relationship                        Connection between entities

  Field                               One data item/value in a record

  Record                              Collection of related fields;
                                      usually one row

  File                                Collection of related records

  Database                            Organized collection of related
                                      data

  Data redundancy                     Same data stored unnecessarily in
                                      multiple places

  Data inconsistency                  Conflicting values for the same
                                      fact

  External level                      What a particular user sees

  Conceptual level                    Overall logical structure of the
                                      database

  Internal level                      How data is physically stored

  Data independence                   Change at one schema level with
                                      minimal/no effect on the next
                                      higher level

  Hierarchical model                  Tree structure; one parent per
                                      child in the classic model

  Network model                       Graph-like structure; a record can
                                      have multiple parent links

  Relational model                    Data represented using tables
                                      (relations)

  ER model                            Conceptual design using entities,
                                      attributes and relationships

  Simple attribute                    Cannot be meaningfully split into
                                      smaller components

  Composite attribute                 Can be split into meaningful
                                      components

  Single-valued attribute             One value for an entity instance

  Multi-valued attribute              Multiple values for an entity
                                      instance

  Derived attribute                   Calculated from other stored data

  Key attribute                       Helps uniquely identify an entity

  Cardinality                         Maximum number of related instances

  Participation                       Whether participation is mandatory
                                      or optional

  Total participation                 Every entity instance must
                                      participate

  Partial participation               Participation is optional for some
                                      instances

  Strong entity                       Has its own key

  Weak entity                         Needs an owner entity's key,
                                      together with its partial key, for
                                      identification

  Super key                           Any attribute set that uniquely
                                      identifies a row

  Candidate key                       Minimal super key

  Primary key                         Candidate key selected as the main
                                      identifier

  Alternate key                       Candidate key not selected as
                                      primary

  Composite key                       Key containing more than one
                                      attribute

  Foreign key                         Attribute(s) referencing a
                                      candidate/primary key in another or
                                      same table

  1:1 mapping                         Put a foreign key in one table,
                                      usually with a UNIQUE constraint

  1:N mapping                         Put the foreign key on the N (many)
                                      side

  M:N mapping                         Create a junction/bridge table
  -----------------------------------------------------------------------

### The fastest memory rules

``` text
Entity = Object
Attribute = Property
Relationship = Connection

Field → Record → File → Database

External = User view
Conceptual = Logical design
Internal = Physical storage

Cardinality = How many at most?
Participation = Must it participate?

1:N → Foreign key on the many side
M:N → Junction table

Super key → Candidate key → Selected candidate = Primary key
```

------------------------------------------------------------------------

# 2. Data Modeling for a Database

## What problem does it solve?

Suppose you are asked to build a college database. You know that you
need to store students, teachers, courses, marks and attendance.

Should you immediately start creating tables? Not yet. First, you should
decide:

-   What information needs to be stored?
-   What are the main objects?
-   What details belong to each object?
-   How are those objects connected?
-   What rules should the data follow?

This planning is called **data modeling**.

## Definition

**Data modeling is the process of identifying, organizing and
representing data, its structure and its relationships before
implementing a database.**

Think of it this way:

-   House → blueprint before construction
-   Database → data model before implementation

## Example: College database

**Entities:** Student, Teacher, Course

**Attributes:** - Student: StudentID, Name, DateOfBirth, Branch -
Teacher: TeacherID, Name - Course: CourseID, CourseName

**Relationships:** - Student enrolls in Course - Teacher teaches Course

## Why is data modeling useful?

1.  It clarifies what data the system needs.
2.  It makes relationships and rules visible before implementation.
3.  It can reduce unnecessary duplication.
4.  It makes communication between developers, users and database
    designers easier.
5.  It gives a clear plan for creating tables.

## Interview thinking

**Question: What can go wrong if we skip data modeling?**

You may create poorly structured tables, duplicate the same facts, miss
important relationships, and make later changes difficult. The exact
problems depend on the application, but planning first helps detect them
early.

------------------------------------------------------------------------

# 3. Records and Files

To understand this topic, build the hierarchy from small pieces to large
collections.

## Field

A **field** is one data item in a record. In a table, a field usually
corresponds to a column value for one row.

Example:

``` text
StudentID = 101
Name      = Rahul
Branch    = CSE
```

`101`, `Rahul` and `CSE` are individual field values.

## Record

A **record** is a collection of related fields describing one instance
of an entity.

``` text
101 | Rahul | CSE
```

This complete student entry is one record. In a relational table, it is
represented by a row (tuple).

## File

A **file** is a collection of related records, traditionally stored and
managed together.

``` text
101 | Rahul | CSE
102 | Aman  | ECE
103 | Priya | CSE
```

This could be a student data file.

## Database

A **database** is an organized collection of related data. It may
contain multiple tables and other database objects; it is not simply
required to be a collection of operating-system files.

## Hierarchy to remember

``` text
Field values → Record → File → Database
```

A useful analogy:

``` text
Words → Sentence → Paragraph → Book
```

## Important clarification

A **field** and an **attribute** are closely related terms, but they are
not always used in exactly the same context: - Attribute describes a
property in a data model (for example, Student.Name). - Field often
refers to a data item in a record or a column/value in a storage or
application context.

Similarly, a **table** is a relational database structure, while a
**file** is a broader storage concept. They are not technically
identical.

------------------------------------------------------------------------

# 4. File System vs DBMS

## What is a file system approach?

In a traditional file-based approach, an application stores data in
separate files and manages those files using its own program logic.

Example:

``` text
Student.txt
101 Rahul CSE
102 Aman ECE

Marks.txt
101 85
102 90

Attendance.txt
101 90%
102 95%
```

## What is a DBMS?

A **Database Management System (DBMS)** is software that helps users
define, create, store, retrieve, update and control data in a database.

Examples include MySQL, PostgreSQL, Oracle Database and Microsoft SQL
Server.

## Why did DBMS become useful?

Imagine Rahul changes his name. If the same student information is
copied into many separate files, every copy may need an update. If one
file is missed, the system may show conflicting information.

This illustrates two important problems.

### Data redundancy

Unnecessary repetition of the same data.

Example: Rahul's address is stored independently in several files.

**Why is it a problem?** - Extra storage may be used. - The same fact
may need updating in many places. - Repeated copies can become
inconsistent.

### Data inconsistency

The same fact has conflicting values in different places.

Example: - Student file: Rahul Gupta - Attendance file: Rahul G.

If these refer to the same student but are not consistently maintained,
applications may treat them as different or display conflicting
information.

## Comparison

  -----------------------------------------------------------------------
  File-based approach                 DBMS approach
  ----------------------------------- -----------------------------------
  Applications often manage separate  DBMS provides centralized
  files themselves                    data-management services

  Duplication can be harder to        Constraints and good design can
  control                             reduce duplication

  Consistency rules may be repeated   Constraints and transactions can
  in application code                 help enforce consistency

  Sharing and concurrent updates can  DBMS provides concurrency-control
  be difficult to coordinate          mechanisms

  Security may be managed separately  DBMS provides database-level users,
  by applications/files               roles and permissions

  Backup/recovery may need custom     DBMS commonly provides backup and
  handling                            recovery facilities

  Querying may require custom         Query languages such as SQL are
  programs                            available in relational DBMSs
  -----------------------------------------------------------------------

**Important:** A DBMS does not automatically eliminate all redundancy,
guarantee perfect consistency, or make every query fast. Good schema
design, constraints, indexes, transactions and administration still
matter.

## Interview question: Why not just use files?

For small, simple tasks, files can be perfectly reasonable. As the
application grows and needs shared access, complex queries, controlled
updates, security, concurrency and recovery, a DBMS provides
capabilities that are difficult to build correctly from scratch.

------------------------------------------------------------------------

# 5. Three-Level Architecture of DBMS

## Start with the problem

When you use a college portal, you may see your name, marks and
attendance. You do not need to know which disk block stores your marks
or how the database organizes its indexes.

Different users may also need different views of the same database.

The three-level architecture separates the user views, the overall
logical design and the physical storage details.

``` text
             Users / Applications
                      |
              External Level
          (different user views)
                      |
             Conceptual Level
          (overall logical schema)
                      |
               Internal Level
          (physical storage details)
                      |
                Stored Data
```

## 1. External level (view level)

This is the level closest to users. Different users or applications can
see different views of the same database.

Example: - Student: own marks and attendance - Teacher: marks and
attendance for assigned classes - Accounts staff: fee-related
information

The external level helps present only the information relevant to a
particular user. Actual access restrictions must also be enforced
through security controls; a view alone should not be treated as the
complete security system.

**Remember:** External = What a particular user/application sees.

## 2. Conceptual level (logical level)

This describes the overall logical structure of the complete database: -
What entities/tables exist - What attributes/columns they have - What
relationships exist - What constraints apply

Example: - Student(StudentID, Name, Branch) - Course(CourseID,
CourseName) - Enrollment(StudentID, CourseID)

It does not describe the exact disk blocks used to store the records.

**Remember:** Conceptual = What data exists and how it is logically
organized.

## 3. Internal level (physical level)

This describes how the DBMS stores and accesses data physically. It can
involve: - Files and pages - Record layouts - Index structures - Storage
organization - Access paths

**Remember:** Internal = How data is physically stored and accessed.

## Data abstraction

**Data abstraction** means hiding lower-level implementation details
from users who do not need them.

Example: A student sees a marks page, not disk pages, indexes or storage
blocks.

## Data independence

Data independence means that changes at one schema level should require
minimal or no changes at the next higher level.

### Physical data independence

Ability to change the internal/physical storage without changing the
conceptual schema or application view.

Example: - Change the file organization. - Add or reorganize an index. -
Move data to a different storage device.

The logical structure presented to applications can remain the same.

### Logical data independence

Ability to change the conceptual schema without requiring changes to all
external views or application programs.

Example: - Add a new attribute or a new relation while preserving
existing user views.

This is generally harder to achieve because applications and views may
depend on the logical structure.

### Interview comparison

  -----------------------------------------------------------------------
  Physical data independence          Logical data independence
  ----------------------------------- -----------------------------------
  Change internal schema              Change conceptual schema

  Higher-level logical structure      External views/programs should
  stays stable                        remain stable

  Generally easier                    Generally harder
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 6. Components of DBMS

A common textbook description lists these components:

1.  Hardware
2.  Software
3.  Data
4.  Procedures
5.  Database access language
6.  People/users

Some books group these differently, so follow the exact grouping used by
your instructor in an exam.

## 1. Hardware

The physical devices on which the database system runs.

Examples: - Servers - CPU - RAM - HDD/SSD - Network devices

## 2. Software

The programs that operate and manage the database.

Examples: - DBMS software such as MySQL or PostgreSQL - Operating
system - Application software - Supporting utilities

## 3. Data

The actual stored facts, together with metadata that describes the
database structure.

Example data: - StudentID = 101 - Name = Rahul

Metadata example: - Name is a VARCHAR column. - StudentID is an integer
primary key.

**Metadata = data about data.**

## 4. Procedures

Documented rules and instructions for operating, securing, backing up
and maintaining the database.

Example: - Who can approve a deletion? - How often is backup taken? -
What is the recovery procedure?

## 5. Database access language

A language or interface used to define, query or modify database data.

For relational databases, SQL is the standard language.

Examples:

``` sql
SELECT * FROM Student;

INSERT INTO Student (StudentID, Name)
VALUES (101, 'Rahul');
```

## 6. Users / People

People who interact with the database system.

-   **DBA (Database Administrator):** manages security, availability,
    backup, recovery, performance and maintenance.
-   **Database designer:** designs schemas, relationships and
    constraints.
-   **Application programmer/developer:** builds applications that
    interact with the database.
-   **End user:** uses the application or database interface.

## Is SQL the only database language?

No. SQL is used by relational database systems such as MySQL and
PostgreSQL. Some non-relational databases provide different query APIs
or query languages.

Also, application languages such as JavaScript, Python, Java and C++ can
communicate with databases through drivers, libraries or APIs. They do
not replace SQL in a relational database; application code can send SQL
queries to the DBMS.

Example flow:

``` text
User → Node.js application → Database driver → SQL query → Relational DBMS
```

MongoDB commonly uses its query/document API (often called MongoDB Query
Language or MQL), rather than traditional SQL.

------------------------------------------------------------------------

# 7. Data Association and Relationship Types

## What is data association?

Data association is the connection between data entities. In ER
modeling, this connection is represented as a **relationship**.

Example: - Student enrolls in Course. - Teacher teaches Course. -
Customer places Order.

The key question is: how many instances on one side can be associated
with instances on the other side?

## 1. One-to-One (1:1)

One instance of A is associated with at most one instance of B, and vice
versa.

Example (depending on the business rules): Person and Passport.

``` text
Person 1 ───── 1 Passport
```

Do not assume every real-world example is automatically 1:1; define the
rules of the system first.

## 2. One-to-Many (1:N)

One instance of A can be associated with many instances of B. Each B
instance is associated with at most one A instance in this relationship.

Example: - One department has many employees. - Each employee belongs to
one department.

``` text
Department 1 ───── N Employee
```

## 3. Many-to-Many (M:N)

Many instances of A can be associated with many instances of B.

Example: - A student can enroll in many courses. - A course can have
many students.

``` text
Student M ───── N Course
```

In a relational implementation, this is normally represented with a
junction table. The reason is explained in [ER-to-Relational
Mapping](#15-er-diagram-to-relational-model-mapping).

------------------------------------------------------------------------

# 8. Classification of Data Models

A **data model** is a set of concepts used to describe data,
relationships, constraints and sometimes operations.

The following are important traditional models.

## 1. Hierarchical model

Organizes records in a tree-like parent-child structure.

``` text
             College
             /     \
           CSE      ECE
          /  \       |
       Rahul Aman   Priya
```

In the classic hierarchical model, a child record has one parent in the
hierarchy.

**Strength:** Works naturally for tree-shaped data.

**Limitation:** Representing relationships that do not fit a tree,
especially many-to-many relationships, is awkward.

## 2. Network model

Organizes records in a graph-like structure with links between records.
A record can participate in multiple parent-child relationships.

**Strength:** More flexible than a strict tree for complex
relationships.

**Limitation:** Navigating and maintaining the links can be more
complex.

## 3. Relational model

Represents data using relations, commonly shown as tables.

Example:

**Student**

  StudentID   Name
  ----------- -------
  1           Rahul
  2           Aman

**Course**

  CourseID   CourseName
  ---------- ------------
  101        DBMS
  102        OS

The relational model is widely used in modern database systems. SQL is
commonly used to define and query relational data.

## 4. Entity-Relationship (ER) model

A high-level conceptual model used to plan a database using: -
Entities - Attributes - Relationships - Constraints

Example:

``` text
[Student] ─── <Enrolls> ─── [Course]
```

The ER model is commonly used during design. It can later be mapped into
a relational schema.

## Comparison

  Model          Main representation
  -------------- ---------------------
  Hierarchical   Tree
  Network        Graph-like links
  Relational     Tables
  ER             Conceptual diagram

**Important distinction:** ER is a conceptual design model; the
relational model represents data as relations/tables. They serve related
but different stages/purposes.

------------------------------------------------------------------------

# 9. ER Model: Entity, Attribute and Relationship

## Why do we need an ER model?

Before creating database tables, we need a clear picture of the objects
in the system, their properties and how they are connected.

The ER model gives us that picture.

## Definition

The **Entity-Relationship (ER) model** is a conceptual data model that
represents entities, their attributes, relationships and constraints.

## 1. Entity

An entity is a distinguishable real-world object or concept about which
data is stored.

Examples: - Student - Employee - Course - Product - Order

A particular student, such as Rahul with StudentID 101, is an **entity
instance**.

An entity type, such as Student, describes the kind of objects being
represented.

## 2. Attribute

An attribute describes a property of an entity.

Student attributes: - StudentID - Name - DateOfBirth - Branch

## 3. Relationship

A relationship represents an association among entities.

Examples: - Student enrolls in Course. - Employee works for
Department. - Customer places Order.

A relationship can also have attributes.

Example: `Enrollment` may have `EnrollmentDate` and `Grade`. These
describe the student's enrollment in a particular course, not just the
student or the course alone.

## Common ER diagram symbols

  Concept                    Common Chen notation
  -------------------------- ----------------------
  Strong entity              Single rectangle
  Weak entity                Double rectangle
  Attribute                  Oval
  Key attribute              Underlined attribute
  Multivalued attribute      Double oval
  Derived attribute          Dashed oval
  Relationship               Diamond
  Identifying relationship   Double diamond
  Total participation        Double line
  Partial participation      Single line

Notation can vary between textbooks and diagramming tools. Use the
notation prescribed by your college.

------------------------------------------------------------------------

# 10. Types of Attributes

We will use a Student entity to understand each type.

## 1. Simple attribute

A simple attribute cannot be meaningfully divided into smaller
components for the purpose of the model.

Example: - DateOfBirth (if treated as one value) - Salary - StudentID

**Logic:** Ask whether splitting it gives meaningful pieces that the
application needs. The classification can depend on the design.

## 2. Composite attribute

A composite attribute can be divided into meaningful sub-attributes.

Example:

``` text
Name
├── FirstName
├── MiddleName
└── LastName
```

Address may be divided into: - HouseNumber - Street - City - State - PIN
code

**Why split it?** If the application needs to search, sort or report
using city or last name independently, separate components are useful.

## 3. Single-valued attribute

An attribute that has one value for a particular entity instance in the
model.

Example: - A student's DateOfBirth - A student's StudentID

This depends on the rules of the application. For example, a person may
have multiple email addresses, so Email would not be single-valued in a
model that stores all of them.

## 4. Multivalued attribute

An attribute that can have multiple values for one entity instance.

Example: - PhoneNumbers - Skills - LanguagesKnown

A student may have multiple phone numbers.

**Why does this matter?** A relational table cell is designed to hold
one value for one column in one row. Storing a list such as
`98765, 91234` in one cell makes searching, validating and updating
individual numbers harder. A separate relation is usually better.

Example:

**Student**

  StudentID   Name
  ----------- -------
  1           Rahul

**StudentPhone**

  StudentID   PhoneNumber
  ----------- -------------
  1           98765
  1           91234

## 5. Derived attribute

A derived attribute can be calculated from other data.

Example: - DateOfBirth is stored. - Age can be calculated from
DateOfBirth and the current date.

``` text
Age = Current date − DateOfBirth
```

**Why might we avoid storing Age?** - It changes as time passes. - If it
is stored and not updated, it becomes incorrect. - It duplicates
information that can be calculated.

Usually, store DateOfBirth and calculate Age when needed. There can be
special performance or historical-reporting reasons to store a derived
value, but then it must be maintained carefully.

Other example: - JoiningDate → YearsOfService

## 6. Key attribute

An attribute, or a set of attributes, that uniquely identifies an entity
instance.

Example: - StudentID - EmployeeID - ISBN for a book edition

Name is usually not a suitable key because two students can have the
same name.

A phone number or email might be unique under a particular application's
rules, but it can change or be shared in some contexts. A stable
generated identifier is often safer.

## Attribute summary

  Attribute type   Meaning                               Example
  ---------------- ------------------------------------- ----------------------
  Simple           Not meaningfully divisible            Salary
  Composite        Has meaningful components             Address
  Single-valued    One value per entity instance         DateOfBirth
  Multivalued      Multiple values per entity instance   PhoneNumbers
  Derived          Calculated from other data            Age from DateOfBirth
  Key              Uniquely identifies an instance       StudentID

**Important:** These categories describe different properties. An
attribute can be both simple and single-valued, for example.

------------------------------------------------------------------------

# 11. Cardinality and Participation Constraints

These two concepts are related but answer different questions.

-   **Cardinality:** How many related instances are allowed at most?
-   **Participation:** Is the relationship compulsory for every entity
    instance, or can it be optional?

## Cardinality

Cardinality specifies the maximum number of relationship instances an
entity instance can participate in.

### 1:1

Example: Person and Passport, if the system rules say each person has at
most one passport record and each passport belongs to at most one
person.

``` text
Person 1 ───── 1 Passport
```

### 1:N

Example: Department and Employee.

-   One department can have many employees.
-   Each employee belongs to at most one department in this model.

``` text
Department 1 ───── N Employee
```

### M:N

Example: Student and Course.

-   One student can take many courses.
-   One course can have many students.

``` text
Student M ───── N Course
```

## Participation

Participation describes whether every instance of an entity must take
part in a relationship.

### Total participation

Every entity instance on that side must participate in at least one
relationship instance.

Example: - Business rule: every employee must belong to a department. -
Then Employee has total participation in `WorksFor`.

In classic ER notation, total participation is shown with a double line.

### Partial participation

Some entity instances may not participate in the relationship.

Example: - A student can exist without joining a club. - Then Student
has partial participation in `MemberOf`.

In classic ER notation, partial participation is shown with a single
line.

## Understand both together

Customer and Order:

-   One customer can place many orders → maximum cardinality is 1:N.
-   A newly registered customer may have no orders → Customer
    participation in PlacesOrder is partial.
-   Every order must belong to a customer → Order participation is
    total, if that is the business rule.

This example shows why cardinality and participation are not
interchangeable.

## Min-max way of thinking

Sometimes participation and cardinality are described using minimum and
maximum values:

-   `0..1` = optional, at most one
-   `1..1` = mandatory, exactly one
-   `0..N` = optional, many possible
-   `1..N` = mandatory, one or more

This notation combines the minimum/participation idea and the
maximum/cardinality idea.

## Why is M:N important?

Suppose: - Rahul takes DBMS, OS and CN. - Aman takes DBMS and OS.

Putting `DBMS, OS, CN` into one Student row creates a list in a cell.
Repeating the student row for every course repeats student details.
Putting many student IDs in a Course cell creates the same problem in
the other direction.

A junction table solves this by storing one relationship per row:

  StudentID   CourseID
  ----------- ----------
  1           101
  1           102
  1           103
  2           101
  2           102

This is the relational implementation of an M:N relationship.

------------------------------------------------------------------------

# 12. Strong Entity and Weak Entity

## Strong entity

A strong entity has its own key that can identify each entity instance
independently.

Example:

**Student(StudentID, Name)**

If StudentID is unique, the student can be identified without borrowing
another entity's key.

Other examples: - Employee with EmployeeID - Product with ProductID -
Department with DepartmentID

## Weak entity

A weak entity cannot be uniquely identified using only its own
attributes in the model. It depends on an owner (strong) entity's key
plus its own partial key.

A weak entity is not "less important." The term describes how it is
identified.

## Example: Employee and Dependent

**Employee**

  EmployeeID   Name
  ------------ -------
  101          Rahul
  102          Aman

**Dependent**

  EmployeeID   DependentName
  ------------ ---------------
  101          Riya
  102          Riya

`DependentName` alone is not unique. But the combination
`(EmployeeID, DependentName)` identifies the dependent in this example.

-   Employee = owner/strong entity
-   Dependent = weak entity
-   DependentName = partial key (assuming it distinguishes dependents of
    the same employee)
-   EmployeeID + DependentName = identifying key

## Why is the owner key needed?

The name `Riya` can appear for dependents of different employees. The
EmployeeID tells us whose dependent it is.

## ER notation

-   Strong entity: single rectangle
-   Weak entity: double rectangle
-   Identifying relationship: double diamond
-   Partial key: commonly shown with a dashed underline in Chen notation

## Interview caution

Whether something is weak depends on the rules and key design. For
example, an OrderItem might be identified by `(OrderID, LineNumber)`. A
globally unique OrderItemID could also be introduced, in which case its
relational table has its own identifier. Do not classify an entity by
its name alone; inspect its identification rules.

------------------------------------------------------------------------

# 13. Keys in DBMS

Keys help identify rows and connect tables. Understand them using one
Student relation.

Assume the following constraints: - StudentID is unique. - Email is
unique. - Name is not guaranteed to be unique.

  StudentID   Name    Email
  ----------- ------- --------------------
  101         Rahul   rahul@example.com
  102         Aman    aman@example.com
  103         Rahul   rahul2@example.com

## 1. Super key

A **super key** is any set of one or more attributes that uniquely
identifies a row.

Examples: - `{StudentID}` - `{Email}` - `{StudentID, Name}` -
`{StudentID, Email}`

Why are the last two also super keys? Because adding extra attributes to
an already unique identifier does not stop it from being unique.

## 2. Candidate key

A **candidate key** is a minimal super key.

Minimal means that no attribute can be removed while keeping the set
unique.

If StudentID and Email are each independently unique: - `{StudentID}` is
a candidate key. - `{Email}` is a candidate key. - `{StudentID, Name}`
is not a candidate key because StudentID alone is already enough.

## 3. Primary key

A **primary key** is the candidate key selected as the main identifier
for the table.

If StudentID is selected, it becomes the primary key.

A primary key must be unique and NOT NULL.

A table has one primary-key constraint, though that key can contain
multiple columns.

## 4. Alternate key

Candidate keys not selected as the primary key are called alternate
keys.

If: - Candidate keys = StudentID, Email - Primary key = StudentID

Then Email is an alternate key.

In SQL, an alternate key is commonly enforced using a `UNIQUE`
constraint, along with `NOT NULL` if the design requires it to behave as
a fully mandatory unique identifier.

## 5. Composite key

A key made from more than one attribute.

Example: StudentCourse(StudentID, CourseID)

  StudentID   CourseID
  ----------- ----------
  1           101
  1           102
  2           101

Neither StudentID nor CourseID alone identifies a row here. The pair
`(StudentID, CourseID)` does, assuming a student can enroll in a
particular course only once.

This pair can be the composite primary key.

## 6. Foreign key

A foreign key is an attribute or group of attributes in one relation
that references a candidate key (commonly the primary key) of another
relation, or sometimes the same relation.

Example:

**Department**

  DeptID   DeptName
  -------- ----------
  10       CSE
  20       ECE

**Student**

  StudentID   Name    DeptID
  ----------- ------- --------
  1           Rahul   10
  2           Aman    20

-   Department.DeptID = primary key
-   Student.DeptID = foreign key referencing Department.DeptID

## Why do we need a foreign key?

Suppose a student row contains DeptID = 99, but Department has no DeptID
99.

That would be a reference to a department that does not exist. A
foreign-key constraint can reject this invalid reference (unless the
column is nullable and the value is NULL).

This helps maintain **referential integrity**.

## Key relationships to remember

``` text
Super key
   └── Minimal super key = Candidate key
             └── One selected candidate key = Primary key

Unselected candidate keys = Alternate keys

Multiple attributes together = Composite key

Reference to another table's key = Foreign key
```

## Common interview clarifications

-   A table has one primary-key constraint, but it may consist of
    multiple columns.
-   A table can have multiple candidate keys.
-   A foreign key can contain duplicate values; many rows may reference
    the same parent row.
-   A foreign key may be NULL if the schema permits it.
-   A foreign key does not have to reference a column literally named
    `ID`; it must reference an eligible candidate key.
-   A foreign key can reference a key in the same table, as in an
    Employee.ManagerID self-reference.

------------------------------------------------------------------------

# 14. ER Constraints

A constraint is a rule that restricts which data or relationships are
valid.

Constraints help protect data correctness and integrity.

In ER modeling, important relationship constraints include:

## 1. Key constraint

A key constraint expresses that an attribute or attribute set uniquely
identifies an entity instance. In relationship modeling, key constraints
can also express restrictions such as an entity being related to at most
one entity on a particular side.

Example: - StudentID uniquely identifies a student.

## 2. Cardinality constraint

Specifies the maximum number of relationship instances.

Examples: - 1:1 - 1:N - M:N

## 3. Participation constraint

Specifies whether participation is mandatory or optional.

-   Total = every entity instance participates.
-   Partial = some entity instances may not participate.

## Do not confuse ER constraints with SQL constraints

At the relational/SQL level, common constraints include: -
`PRIMARY KEY` - `FOREIGN KEY` - `UNIQUE` - `NOT NULL` - `CHECK`

These enforce rules on tables and columns. They are related to database
integrity, but they are not simply alternate names for ER cardinality
and participation.

Example:

``` sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Age INT CHECK (Age >= 0)
);
```

------------------------------------------------------------------------

# 15. ER Diagram to Relational Model Mapping

This process converts the conceptual ER design into relations (tables)
that can be implemented in a relational DBMS.

## Rule 1: Strong entity → separate table

ER entity:

``` text
Student(StudentID, Name, Branch)
```

Relational table:

**Student**

  StudentID (PK)   Name   Branch
  ---------------- ------ --------

Why? A strong entity type represents a set of independently identifiable
objects, so it maps naturally to a relation with its key.

## Rule 2: Composite attribute → store its components

ER attribute:

``` text
Name
├── FirstName
└── LastName
```

Table columns:

  StudentID   FirstName   LastName
  ----------- ----------- ----------

Why? The components can be searched, filtered and updated independently.

## Rule 3: Multivalued attribute → separate table

Suppose Student has multiple phone numbers.

**Student**

  StudentID (PK)   Name
  ---------------- ------

**StudentPhone**

  StudentID (FK)   PhoneNumber
  ---------------- -------------

A common primary key for StudentPhone is `(StudentID, PhoneNumber)`, if
a student cannot have the same phone value repeated.

Why? Each phone number is stored as its own value in its own row, rather
than as a comma-separated list in one cell.

## Rule 4: Derived attribute → usually calculate when needed

If Age is derived from DateOfBirth, store DateOfBirth and calculate Age
when required.

Why? Storing both can create stale or inconsistent values. There may be
special reasons to store a derived value, but it then needs a reliable
update strategy.

## Rule 5: 1:1 relationship → foreign key in one table

Example: Person and Passport, under a one-to-one business rule.

**Person**

  PersonID (PK)   Name
  --------------- ------

**Passport**

  PassportNo (PK)   PersonID (FK, UNIQUE)
  ----------------- -----------------------

The `UNIQUE` constraint on Passport.PersonID ensures that one person is
not linked to multiple passport rows through this foreign key. If every
person must have a passport, that additional participation rule needs to
be enforced too; a foreign key alone does not enforce every possible
total-participation rule.

For a 1:1 relationship, the foreign key is often placed on the side with
total participation, where practical. The exact design depends on
nullability and business rules.

## Rule 6: 1:N relationship → foreign key on the N side

Example: One Department has many Students; each Student belongs to one
Department.

**Department**

  DeptID (PK)   DeptName
  ------------- ----------

**Student**

  StudentID (PK)   Name   DeptID (FK)
  ---------------- ------ -------------

Why does the foreign key go on the many side?

Each student row needs to identify its department. A single department
can be referenced by many student rows.

``` text
Department (1) ───── (N) Student
                         |
                    DeptID as FK
```

## Rule 7: M:N relationship → junction table

Example: Student and Course.

**Student**

  StudentID (PK)   Name
  ---------------- ------

**Course**

  CourseID (PK)   CourseName
  --------------- ------------

**Enrollment**

  StudentID (FK)   CourseID (FK)   EnrollmentDate
  ---------------- --------------- ----------------

The pair `(StudentID, CourseID)` can be the composite primary key if
each student can enroll in a course only once.

### Why is the junction table needed?

A student can have many courses, and a course can have many students.

If we put CourseIDs in one Student cell, we store a list in a single
field. If we repeat the Student row once per course, student details are
duplicated. The junction table stores each association as a separate
row, without repeating the student's and course's descriptive details.

It can also store attributes of the relationship, such as EnrollmentDate
or Grade.

## Rule 8: Weak entity → include owner key

Example: Employee and Dependent.

**Employee**

  EmployeeID (PK)   Name
  ----------------- ------

**Dependent**

  EmployeeID (PK, FK)   DependentName (PK)   DateOfBirth
  --------------------- -------------------- -------------

The composite primary key is `(EmployeeID, DependentName)` under the
assumption that a dependent name is unique within one employee's
dependents.

Why? Dependent is identified using the owner's key plus its partial key.

## Mapping summary

  ER element              Common relational mapping
  ----------------------- ------------------------------------------------
  Strong entity           Create a table
  Simple attribute        Create a column
  Composite attribute     Use its component columns
  Multivalued attribute   Create a separate table
  Derived attribute       Usually calculate when needed
  1:1 relationship        Foreign key in one table, commonly with UNIQUE
  1:N relationship        Foreign key on the N side
  M:N relationship        Junction/bridge table
  Weak entity             Table containing owner key and partial key

------------------------------------------------------------------------

# 16. Important Interview Questions with Answers

These questions cover the topics in this module. Try answering each one
aloud before reading the answer.

## Fundamentals

### Q1. What is a DBMS?

A DBMS is software used to define, create, store, retrieve, update and
control data in a database.

### Q2. Why do we need a DBMS instead of managing files ourselves?

As data and users grow, a DBMS provides structured querying, controlled
concurrent access, security, integrity constraints, transactions and
recovery facilities that would otherwise need to be built and maintained
by applications.

### Q3. What is data modeling?

It is the process of identifying and representing the data, structure,
relationships and constraints of a system before database
implementation.

### Q4. What is data redundancy?

Unnecessary repetition of the same data in multiple places.

### Q5. What is data inconsistency?

A situation where copies of the same fact contain conflicting values.

### Q6. What is the difference between a field, record and file?

A field is an individual data item, a record is a collection of related
fields, and a file is a collection of related records.

### Q7. Are a table and a file the same?

No. A table is a relational structure with rows and columns. A file is a
general storage concept. Both may hold records, but they are not
technically identical.

## Architecture

### Q8. Explain the three-level architecture.

External level provides user-specific views, conceptual level describes
the overall logical database structure, and internal level describes
physical storage.

### Q9. What is data abstraction?

Hiding unnecessary implementation details and showing users only the
information they need.

### Q10. What is data independence?

The ability to change a schema at one level without requiring
corresponding changes at the next higher level.

### Q11. Difference between logical and physical data independence?

Physical data independence concerns changes to physical storage while
preserving the logical schema. Logical data independence concerns
changes to the conceptual schema while preserving external
views/programs. Logical data independence is generally harder.

## Components and languages

### Q12. What are the common components of a DBMS environment?

Hardware, software, data, procedures, database access language and
people/users.

### Q13. What does a DBA do?

A DBA manages database security, access, backup, recovery, availability,
performance and maintenance.

### Q14. Is SQL the only database language?

No. SQL is standard for relational databases. Other database systems may
use different query languages or APIs.

### Q15. What is metadata?

Metadata is data about data, such as column names, data types,
constraints and schema definitions.

## Data models and ER model

### Q16. What is a data model?

A collection of concepts used to describe data, relationships and
constraints.

### Q17. Name the traditional data models discussed here.

Hierarchical, network, relational and ER models.

### Q18. What is the difference between ER and relational models?

ER is a conceptual model used to describe entities and relationships.
The relational model represents data as relations/tables.

### Q19. What is an entity?

A distinguishable real-world object or concept about which data is
stored.

### Q20. What is an attribute?

A property that describes an entity.

### Q21. What is a relationship?

An association among entities.

### Q22. Can a relationship have attributes?

Yes. For example, an Enrollment relationship can have EnrollmentDate and
Grade.

## Attribute types

### Q23. Difference between simple and composite attributes?

A simple attribute is not meaningfully split further in the model. A
composite attribute has meaningful components, such as Address split
into City, State and PIN code.

### Q24. Difference between single-valued and multivalued attributes?

A single-valued attribute has one value per entity instance. A
multivalued attribute can have several values, such as multiple phone
numbers.

### Q25. Why is Age often a derived attribute?

Because it can be calculated from DateOfBirth and the current date.
Storing both can create outdated values.

### Q26. Is Name always a simple attribute?

No. It can be modeled as a composite attribute if the system needs
separate FirstName, MiddleName and LastName components.

## Cardinality, participation and entities

### Q27. What is cardinality?

It specifies the maximum number of relationship instances an entity
instance can participate in.

### Q28. What is participation?

It specifies whether every entity instance must participate in a
relationship or whether participation is optional.

### Q29. Difference between total and partial participation?

Total means every instance on that side must participate. Partial means
some instances may not participate.

### Q30. Difference between cardinality and participation?

Cardinality asks "how many at most?" Participation asks "is
participation compulsory?"

### Q31. What is a strong entity?

An entity that has its own key for identifying its instances.

### Q32. What is a weak entity?

An entity that cannot be uniquely identified by its own attributes alone
and needs the owner's key along with its partial key.

### Q33. What is a partial key?

An attribute of a weak entity that distinguishes weak-entity instances
belonging to the same owner, but is not globally sufficient by itself.

## Keys

### Q34. What is a super key?

Any set of attributes that uniquely identifies a row.

### Q35. What is a candidate key?

A minimal super key: no attribute can be removed while retaining
uniqueness.

### Q36. Difference between super key and candidate key?

A super key may contain unnecessary attributes. A candidate key is
minimal.

### Q37. What is a primary key?

The candidate key selected as the main identifier for a table.

### Q38. Can a table have multiple candidate keys?

Yes. One is selected as the primary key; the others are alternate keys.

### Q39. Can a primary key be NULL?

No. Primary-key values must be unique and non-NULL.

### Q40. What is an alternate key?

A candidate key that was not selected as the primary key.

### Q41. What is a composite key?

A key formed using more than one attribute.

### Q42. What is a foreign key?

An attribute or attribute set that references a candidate key, commonly
a primary key, in another or the same table.

### Q43. Can a foreign key contain duplicate values?

Yes. Many child rows can refer to the same parent row.

### Q44. Can a foreign key be NULL?

Yes, if the schema permits it and the relationship is optional.

### Q45. Why do we need foreign keys?

They help enforce referential integrity by preventing references to
parent keys that do not exist.

## Mapping and design scenarios

### Q46. How do you map a strong entity?

Create a relation/table containing its simple attributes and key.

### Q47. How do you map a composite attribute?

Use separate columns for its meaningful components.

### Q48. How do you map a multivalued attribute?

Create a separate table containing the owner key and one value per row.

### Q49. Where does the foreign key go in a 1:N relationship?

Normally on the N (many) side.

### Q50. How do you map an M:N relationship?

Create a junction table containing foreign keys to both participating
tables. The pair of foreign keys often forms a composite primary key.

### Q51. Why can't we directly put an M:N relationship into one table column?

A list of related IDs in one cell makes individual values difficult to
constrain, search and update. Repeating entity details creates
duplication. A junction table stores each association as its own row.

### Q52. How do you map a weak entity?

Create a table containing its attributes, the owner's key as a foreign
key, and usually a primary key formed from the owner key plus the weak
entity's partial key.

### Q53. Design a Student-Course relationship.

Create Student, Course and Enrollment tables. Enrollment contains
StudentID and CourseID as foreign keys; their pair can be the composite
primary key.

### Q54. A customer can place many orders. What is the cardinality?

Customer to Order is 1:N, assuming each order belongs to one customer.

### Q55. Can a customer exist without placing an order?

Yes, if the business rules permit newly registered customers. Customer
participation in PlacesOrder is then partial.

### Q56. Every order must belong to a customer. What is the participation of Order?

Total participation, if the business rule requires every order to have a
customer.

### Q57. Is a room number alone always enough to identify a hotel room?

Not necessarily. Room 101 can exist in multiple hotels. A combination
such as `(HotelID, RoomNumber)` can identify it.

### Q58. Is a phone number a weak entity?

Not merely because it has multiple values. It is usually modeled as a
multivalued attribute or as rows in a separate phone table. Weak entity
is about identification dependence, not about having multiple values.

------------------------------------------------------------------------

# 17. Final One-Page Revision

## Core definitions

``` text
DBMS       = Software to manage databases
Database   = Organized collection of related data
Data model = Concepts used to describe data and rules
Entity     = Object/concept
Attribute  = Property
Relationship = Association between entities
```

## File and DBMS basics

``` text
Field → Record → File → Database

Redundancy   = Unnecessary duplicate data
Inconsistency = Conflicting copies of the same fact
```

## Three-level architecture

``` text
External   = User-specific view
Conceptual = Overall logical structure
Internal   = Physical storage

Physical data independence = Change storage, preserve logical schema
Logical data independence  = Change logical schema, preserve external views
```

## Data models

``` text
Hierarchical = Tree
Network      = Graph-like links
Relational   = Tables
ER           = Conceptual design diagram
```

## ER model

``` text
Entity      = Rectangle
Attribute   = Oval
Relationship = Diamond

Key attribute       = Underlined
Multivalued         = Double oval
Derived             = Dashed oval
Weak entity         = Double rectangle
Identifying relation = Double diamond
Total participation = Double line
```

## Attribute types

``` text
Simple       = Not meaningfully divisible
Composite    = Meaningful subparts
Single-valued = One value
Multivalued  = Multiple values
Derived      = Calculated from other data
Key          = Uniquely identifies
```

## Relationship constraints

``` text
1:1 = One-to-one
1:N = One-to-many
M:N = Many-to-many

Total participation   = Mandatory
Partial participation = Optional

Cardinality   = Maximum count
Participation = Mandatory or optional?
```

## Entities and keys

``` text
Strong entity = Own key
Weak entity   = Owner key + partial key

Super key     = Any unique attribute set
Candidate key = Minimal super key
Primary key   = Selected candidate key
Alternate key = Unselected candidate key
Composite key = Multiple attributes
Foreign key   = References another key
```

## ER-to-relational mapping

``` text
Strong entity       → Table
Composite attribute → Component columns
Multivalued attribute → Separate table
Derived attribute   → Usually calculate
1:1                 → FK in one table + suitable UNIQUE rule
1:N                 → FK on N side
M:N                 → Junction table
Weak entity         → Owner key + partial key
```

------------------------------------------------------------------------

## How to prepare this module for interviews

1.  Learn the meaning of each term, but do not stop at the definition.
2.  For every concept, ask yourself **why** the design rule exists.
3.  Practice drawing ER diagrams for a college, library, shopping app
    and food-delivery app.
4.  Convert each ER diagram into tables and identify primary and foreign
    keys.
5.  Explain your reasoning aloud: interviewers often test whether you
    can apply a concept to a new situation.

**Golden habit:** When you see a database-design question, identify the
entities first, then their attributes, keys, relationships, cardinality
and participation. Only then map the design into tables.
