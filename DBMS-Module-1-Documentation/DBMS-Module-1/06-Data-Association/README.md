# 06. Data Association

[← Module Home](../README.md)

## 1. Data becomes useful when we can connect it

Imagine a college database has these two lists:

**Student**

| Roll No | Name |
|---:|---|
| 101 | Asha |
| 102 | Rahul |

**Course**

| Course ID | Course Name |
|---|---|
| C01 | DBMS |
| C02 | Operating Systems |

These lists tell us who the students are and what courses exist. But they do not yet tell us which student takes which course.

We need to represent the association between the data.

## 2. What is data association?

Data association means representing a meaningful connection between data items or data entities.

For example:
- A student enrolls in a course.
- A teacher teaches a course.
- A customer places an order.
- An employee works in a department.

The association tells us how one piece of data is related to another.

## 3. Why is association important?

Without associations, data may exist in separate collections but the system cannot clearly express how they are connected.

A college portal needs to answer questions such as:
- Which courses is Asha enrolled in?
- Which students are enrolled in DBMS?
- Which teacher teaches Operating Systems?

Associations make such questions meaningful.

## 4. A visual example

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : enrolls_in
    STUDENT {
        int roll_no
        string name
    }
    COURSE {
        string course_id
        string course_name
    }
```

The line labelled `enrolls_in` represents the association.

## 5. Association is not the same as an attribute

Compare:

- `Student.name` is an attribute. It describes a student.
- `Student enrolls in Course` is a relationship. It connects a student and a course.

A name belongs to one entity. Enrollment connects two entity types.

## 6. Relationship examples

| Entity A | Association / relationship | Entity B |
|---|---|---|
| Student | enrolls in | Course |
| Teacher | teaches | Course |
| Customer | places | Order |
| Employee | works in | Department |

Later, when we study cardinality, we will describe how many instances can participate in each association.

## 7. Common confusion

**“If I store a course name inside the Student record, have I modeled the relationship properly?”**

Not necessarily. If a student can take several courses, a single course-name field cannot represent the full relationship cleanly. We need a structure that represents the association according to its actual rules.

## 8. Interview answer

> Data association represents meaningful connections between data items or entities. For example, a Student enrolls in a Course. It is important because real-world information is connected, and a database must preserve those connections so that meaningful queries can be performed.

## 9. Quick revision

- Attribute = describes an entity.
- Relationship/association = connects entities.
- Example: `Student.name` is an attribute; `Student enrolls in Course` is a relationship.

## 10. Practice

1. Identify the relationship in “A teacher teaches a course.”
2. Is `employee_salary` an attribute or an association?
3. Why is a relationship needed in a college database?
4. Give two more real-world examples of associations.

[Next: Classification of Data Models →](../07-Classification-of-Data-Models/README.md)
