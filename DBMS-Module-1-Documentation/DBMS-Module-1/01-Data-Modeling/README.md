# 01. Data Modeling

[← Module Home](../README.md)

## 1. Start with a real problem

Imagine a college wants to store information about students, courses, teachers and marks.

At first, someone may say: “Just save all the information somewhere.” But that immediately raises questions:

- What information should be stored?
- How should it be arranged?
- How will we identify one student from another?
- How will we represent that a student enrolls in a course?
- How can we avoid storing confusing or repeated information?

We need a plan before creating tables. That plan is called a **data model**.

## 2. What is a data model?

> **A data model is a collection of concepts used to describe the structure of a database, the relationships among data, and the rules or constraints that the data must follow.**

In simple words, a data model is the blueprint of a database.

Think about constructing a house. You do not randomly place rooms, doors and windows. First, you create a floor plan. Similarly, before creating database tables, we decide what data exists and how different pieces of data connect.

## 3. Why do we need it?

Without a model, different developers may store the same information in different ways. One person may call a field `student_name`, another may call it `name`, and another may store the full student details in one large text field.

A model gives the design a shared structure.

It helps us:
- decide which entities or objects exist;
- decide which properties describe them;
- define relationships between them;
- define rules that valid data must satisfy;
- communicate the design before implementation.

## 4. A small example

Suppose our college database needs two main things:

**Student**
- Roll number
- Name
- Email

**Course**
- Course ID
- Course name

A student can enroll in a course. That connection is also part of the model.

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : enrolls_in
    STUDENT {
        int roll_no
        string name
        string email
    }
    COURSE {
        int course_id
        string course_name
    }
```

Notice that we are not discussing SQL syntax yet. We are describing the information and its meaning. That is the modeling stage.

## 5. How the idea moves toward implementation

```mermaid
flowchart TD
    A[Understand real-world requirements] --> B[Identify data objects]
    B --> C[Identify their properties]
    C --> D[Identify relationships]
    D --> E[Add rules and constraints]
    E --> F[Create a formal data model]
    F --> G[Implement the database]
```

A useful way to remember the order:

1. **What things do we need to store?**
2. **What do we need to know about each thing?**
3. **How are those things connected?**
4. **What rules must always be true?**

## 6. Data model vs database

| Data model | Database |
|---|---|
| Describes how data should be organized | Holds the actual stored data |
| Acts like a blueprint | Acts like the constructed building |
| Defines structure and relationships | Contains records that follow that structure |
| Created during design | Used during operation |

## 7. Common misunderstanding

**Misconception:** “A data model is just a diagram.”

A diagram can represent a data model, but the model is the underlying set of concepts and rules. It includes structure, relationships and constraints—not merely the drawing.

## 8. Interview perspective

**Question: What is data modeling and why is it important?**

A strong beginner-friendly answer:

> Data modeling is the process of describing what data a system needs, how that data is structured, how different data items are related, and what rules they must follow. It is important because it gives us a clear blueprint before implementation, reduces ambiguity and helps create a consistent database design.

## 9. Quick revision

- Data model = database blueprint.
- It describes structure, relationships and constraints.
- Modeling should happen before implementation.
- An ER model is one way to represent data requirements visually.

## 10. Check your understanding

1. Why should we design a database before creating tables?
2. In a college system, name two possible entities and three attributes for each.
3. Is an ER diagram the entire meaning of a data model? Explain.
4. What is the difference between a data model and the actual database?

[Next: Records and Files →](../02-Records-and-Files/README.md)
