# 10. Cardinality and Participation Constraints

[← Module Home](../README.md)

## 1. A relationship needs rules

Suppose students enroll in courses. We know that Student and Course are connected, but we still need to answer:

- Can one student enroll in many courses?
- Can one course have many students?
- Must every student be enrolled in at least one course?
- Can a course exist before any student enrolls?

Cardinality and participation constraints answer these questions.

## 2. Cardinality ratio

Cardinality describes the maximum number of relationship instances in which an entity instance can participate.

The common relationship types are:

### A. One-to-one (1:1)

One entity instance is associated with at most one instance on the other side, and vice versa.

Example: Suppose each person has one passport, and each passport belongs to one person (under a simplified model).

```mermaid
erDiagram
    PERSON ||--|| PASSPORT : has
```

### B. One-to-many (1:N)

One entity instance can be associated with many instances on the other side, but each of those instances is associated with one on the first side.

Example: One Department has many Employees; each Employee belongs to one Department.

```mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : has
```

### C. Many-to-one (N:1)

This is the same relationship viewed from the opposite direction.

Many employees belong to one department.

### D. Many-to-many (M:N)

Many instances on both sides can be associated with many instances on the other side.

Example: Many Students enroll in many Courses.

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : enrolls_in
```

## 3. Participation constraint

Participation describes whether every entity instance must take part in a relationship.

### A. Total participation

Every entity instance must participate in at least one relationship instance.

Example: If the business rule says every employee must belong to a department, Employee has total participation in the Works_In relationship.

In traditional ER notation, total participation is commonly shown with a double line.

### B. Partial participation

Participation is optional for some entity instances.

Example: A department may exist before any employee is assigned to it. Department has partial participation in the relationship.

In traditional ER notation, partial participation is commonly shown with a single line.

## 4. Cardinality vs participation

These are not the same question.

| Cardinality | Participation |
|---|---|
| Asks “How many at most?” | Asks “Must it participate?” |
| 1:1, 1:N, M:N | Total or partial |
| Describes maximum association | Describes minimum participation (mandatory/optional) |

Think:
- Cardinality = maximum.
- Participation = minimum/mandatory nature.

## 5. Min-max perspective

A relationship can also be described using minimum and maximum values.

For example:
- Employee: `(1,1)` in Works_In means every employee must work in exactly one department.
- Department: `(0,N)` means a department may have zero or many employees.

This makes the business rule explicit.

## 6. Step-by-step example

Rule: Every employee must belong to exactly one department. A department can have zero or many employees.

| Side | Minimum | Maximum | Meaning |
|---|---:|---:|---|
| Employee | 1 | 1 | Mandatory, exactly one department |
| Department | 0 | Many | Optional, may have many employees |

So:
- Employee participation is total.
- Department participation is partial.
- The relationship is one-to-many from Department to Employee.

## 7. Common mistakes

- M:N does not mean every entity must participate.
- Total participation does not mean “many.”
- 1:N and N:1 are the same relationship viewed from opposite sides.
- Cardinality describes the maximum; participation describes whether participation is required.

## 8. Interview answer

> Cardinality specifies the maximum number of relationship instances an entity can participate in, such as 1:1, 1:N and M:N. Participation specifies whether participation is mandatory or optional. Total participation is mandatory, while partial participation is optional.

## 9. Quick revision

```text
1:1 = one to one
1:N = one to many
N:1 = many to one
M:N = many to many

Total participation  = mandatory
Partial participation = optional
```

## 10. Practice

1. One department has many employees; each employee belongs to one department. Identify the cardinality.
2. Every employee must belong to a department. Is Employee participation total or partial?
3. A course may exist before any student enrolls. What is Course participation?
4. Can a many-to-many relationship have partial participation? Explain.
5. For Employee `(1,1)` and Department `(0,N)`, explain the business rule.

[Next: Strong and Weak Entities →](../11-Strong-and-Weak-Entities/README.md)
