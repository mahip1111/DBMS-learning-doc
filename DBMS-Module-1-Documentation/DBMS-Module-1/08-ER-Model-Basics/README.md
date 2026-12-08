# 08. ER Model Basics — Entity, Attribute and Relationship

[← Module Home](../README.md)

## 1. Why do we need an ER model?

Before building database tables, we need to understand the real-world objects and how they interact.

For a college system, we may have students, courses and teachers. Students have names and roll numbers. Courses have course IDs and titles. Students enroll in courses.

The **Entity-Relationship (ER) model** helps us describe these things visually.

## 2. What is the ER model?

> **The ER model is a conceptual data model used to represent entities, their attributes and the relationships among entities.**

It is useful during database design because it lets us discuss the structure before choosing the final table implementation.

## 3. Entity

An **entity** is a distinguishable real-world object or concept about which we want to store data.

Examples:
- Student
- Course
- Teacher
- Department
- Order

An entity type describes a category. An entity instance is one particular member of that category.

Example:
- `Student` = entity type.
- Student with roll number 101 = one entity instance.

## 4. Entity set

An entity set is a collection of similar entities of the same type.

For example, all students in a college form the Student entity set.

## 5. Attribute

An **attribute** is a property that describes an entity.

For Student:
- Roll number
- Name
- Email
- Date of birth

```text
             (Name)
                |
(Roll No) — [STUDENT] — (Email)
                |
          (Date of Birth)
```

In a common ER notation:
- rectangle = entity;
- oval = attribute;
- diamond = relationship.

## 6. Relationship

A **relationship** describes an association among entities.

Examples:
- Student enrolls in Course.
- Teacher teaches Course.
- Employee works in Department.

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : ENROLLS_IN
```

The relationship is not an attribute of only one entity. It connects the participating entity types.

## 7. Degree of relationship

The degree tells us how many entity types participate in a relationship.

- Unary/recursive: one entity type relates to itself.
- Binary: two entity types participate.
- Ternary: three entity types participate.

Examples:
- Employee supervises Employee — unary.
- Student enrolls in Course — binary.
- Supplier supplies Part to Project — ternary.

## 8. ER notation at a glance

| ER element | Common notation |
|---|---|
| Entity | Rectangle |
| Weak entity | Double rectangle |
| Attribute | Oval |
| Key attribute | Underlined attribute |
| Multivalued attribute | Double oval |
| Derived attribute | Dashed oval |
| Relationship | Diamond |
| Identifying relationship | Double diamond |

Different diagramming tools may use slightly different visual conventions, but these are common textbook symbols.

## 9. A complete mini-example

```text
       (Roll No)             (Course ID)
            |                     |
        [STUDENT] ---◇ ENROLLS ◇--- [COURSE]
            |                     |
          (Name)              (Title)
```

Read it as:
- Student is an entity.
- Course is an entity.
- Roll number and name describe Student.
- Course ID and title describe Course.
- Enrolls connects Student and Course.

## 10. Common mistakes

- An entity is not an attribute.
- A relationship is not the same as a field.
- An entity type is not the same as one entity instance.
- An ER diagram describes a conceptual design; it is not yet the final SQL schema.

## 11. Interview answer

> The ER model is a conceptual model that represents a database using entities, attributes and relationships. An entity is an object we store information about, an attribute describes that entity, and a relationship represents an association between entities.

## 12. Quick revision

- Entity = thing/object/concept.
- Attribute = property of that thing.
- Relationship = connection between entities.
- Entity set = collection of similar entity instances.
- Degree = number of participating entity types.

## 13. Practice

1. In a library system, identify three entities.
2. Give four attributes of a Book entity.
3. Identify the relationship between Member and Book.
4. What is the difference between an entity type and an entity instance?
5. What is the degree of `Employee supervises Employee`?

[Next: Attributes, Keys and Constraints →](../09-Attributes-Keys-and-Constraints/README.md)
