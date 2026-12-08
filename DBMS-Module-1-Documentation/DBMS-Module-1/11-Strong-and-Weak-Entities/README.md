# 11. Strong and Weak Entities

[← Module Home](../README.md)

## 1. Can every entity identify itself?

A Student can often be identified by a roll number. An Employee can often be identified by an employee ID.

But consider a Dependent of an Employee. A dependent may be identified by their name only within the context of that employee. Two different employees may each have a dependent named “Riya”.

So `dependent_name` alone may not uniquely identify a dependent across the whole database.

This is where the idea of a weak entity becomes useful.

## 2. Strong entity

A **strong entity** has its own key attribute(s) that can identify its instances independently.

Example:
- Student(roll_no, name)
- Employee(employee_id, name)

The entity has its own identifier.

Common ER notation: single rectangle.

## 3. Weak entity

A **weak entity** does not have a complete key of its own. It depends on an owner (strong) entity for identification.

Example:
- Employee(employee_id, name)
- Dependent(dependent_name, age)

A dependent is identified using:
- the employee's key; and
- the dependent's partial key, such as dependent name.

Common ER notation:
- weak entity: double rectangle;
- identifying relationship: double diamond;
- partial key: often shown with a dashed underline.

## 4. Visual example

```mermaid
erDiagram
    EMPLOYEE ||--o{ DEPENDENT : has
    EMPLOYEE {
        int employee_id PK
        string name
    }
    DEPENDENT {
        int employee_id PK, FK
        string dependent_name PK
        int age
    }
```

Here, `(employee_id, dependent_name)` can form the key for the dependent relation, assuming dependent names are unique per employee.

## 5. Why does the weak entity depend on the owner?

Imagine deleting the employee record. If the dependent is defined only in relation to that employee, the dependent record may no longer make sense in the database.

This is called existence dependency: the weak entity's existence is tied to the owner entity according to the model's rules.

## 6. Strong vs weak

| Strong entity | Weak entity |
|---|---|
| Has its own key | Does not have a complete key independently |
| Can be identified independently | Identified using owner key + partial key |
| Does not require an owner entity for identification | Depends on an owner entity |
| Single rectangle in common ER notation | Double rectangle in common ER notation |

## 7. Important distinction: weak does not mean unimportant

A weak entity is not “less important” or “less powerful.” Weak refers to its identification dependency in the data model.

## 8. Mapping idea

When converting a weak entity to a relational table:
1. Include the owner's primary key.
2. Include the weak entity's partial key.
3. Use the combination as the primary key (in the usual mapping).
4. Keep the owner's key as a foreign key referencing the owner table.

Example:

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

## 9. Interview answer

> A strong entity has its own key and can be identified independently. A weak entity does not have a complete key of its own; it is identified through an owner entity's key together with its partial key. For example, a dependent may be identified by employee ID plus dependent name.

## 10. Quick revision

- Strong = own key.
- Weak = owner key + partial key.
- Weak entity depends on an owner for identification/existence.
- Weak entity is commonly drawn using a double rectangle.

## 11. Practice

1. Is a Student with a unique roll number strong or weak?
2. Why might Dependent be a weak entity?
3. What is a partial key?
4. What columns could form the primary key of Dependent?
5. Does “weak” mean the entity is unimportant?

[Next: ER Diagrams and Mapping →](../12-ER-Diagrams-and-Mapping/README.md)
