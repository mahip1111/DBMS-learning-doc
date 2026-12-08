# Module 1 — Practice Questions

[← Module Home](../README.md)

Try answering before opening the topic notes.

## A. Short-answer questions

1. Define data modeling.
2. Arrange field, record, file and database in order.
3. Explain data redundancy and inconsistency using a college example.
4. Name the three levels of DBMS architecture.
5. Differentiate physical and logical data independence.
6. What is the role of a query processor?
7. Classify CREATE, UPDATE, SELECT, REVOKE and ROLLBACK.
8. Define entity, attribute and relationship.
9. What is the difference between a composite and multivalued attribute?
10. Define super key and candidate key.
11. Differentiate total and partial participation.
12. What is a weak entity?

## B. Scenario questions

### Scenario 1 — College courses
A student can enroll in multiple courses, and each course can have many students.

- Identify the entities.
- Identify the relationship.
- State the cardinality.
- Explain how to map it into tables.

### Scenario 2 — Departments and employees
Each employee must belong to exactly one department. A department may have no employees or many employees.

- State the cardinality.
- State participation for each side.
- Where should the foreign key be placed?

### Scenario 3 — Multiple phone numbers
A student may have multiple phone numbers.

- Identify the attribute type.
- How should it be represented in relational tables?
- What key could identify a phone-number row?

### Scenario 4 — Employee dependents
A dependent is identified by the employee they belong to and the dependent's name.

- Is Dependent strong or weak?
- What is its partial key?
- What forms its primary key?

### Scenario 5 — User views
Students see marks; teachers see their course rosters; administrators see the complete academic structure.

- Which architecture level explains these different views?
- Which level describes the complete logical design?

## C. Mapping exercises

For each ER design, write the tables and identify primary and foreign keys.

1. Person — Passport (1:1).
2. Department — Employee (1:N).
3. Student — Course (M:N).
4. Student — PhoneNumber (multivalued attribute).
5. Employee — Dependent (weak entity).

## D. Answer-check hints

1. M:N needs a junction table.
2. 1:N places the foreign key on the N-side.
3. A 1:1 foreign key needs uniqueness.
4. A multivalued attribute normally becomes a separate table.
5. A weak entity uses owner key + partial key.
6. Cardinality is maximum; participation is mandatory/optional.
