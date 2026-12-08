# 09. Attributes, Keys and Constraints

[← Module Home](../README.md)

## 1. Attributes describe entities in different ways

Suppose a Student entity has a name, address, phone number and date of birth. These attributes do not all behave in the same way.

Some can be broken into smaller parts. Some can have multiple values. Some can be calculated from other values. Understanding these differences helps us design the ER model correctly.

## 2. Simple (atomic) attribute

A simple attribute is treated as one indivisible value for the purpose of the model.

Example:
- Age
- Gender (when modeled as a single value)
- Roll number

The exact meaning of “atomic” depends on the requirements. If the application needs to search city and postal code separately, a single combined address field may not be suitable.

## 3. Composite attribute

A composite attribute can be divided into meaningful smaller components.

Example: Name may be modeled as:
- First name
- Middle name
- Last name

Address may be modeled as:
- House number
- Street
- City
- State
- Postal code

```text
              Name
          /    |     \
      First  Middle  Last
```

Why do this? If the system needs to sort by last name or search by city, separate components are useful.

## 4. Single-valued attribute

A single-valued attribute has one value for each entity instance under the chosen model.

Example: one date of birth for one student.

## 5. Multivalued attribute

A multivalued attribute can have multiple values for one entity instance.

Example: a student may have more than one phone number.

It is often represented by a double oval in ER diagrams.

```text
[STUDENT] —— ((Phone Number))
```

When converting to relational tables, a multivalued attribute is commonly moved to a separate table so that each value can be stored as a separate row.

## 6. Derived attribute

A derived attribute can be calculated from another stored attribute.

Example:
- Date of birth is stored.
- Age is calculated from date of birth and the current date.

A derived attribute is often shown using a dashed oval.

Why might we avoid storing age directly? Because it changes as time passes. If we store it and never update it, it becomes incorrect.

## 7. Stored attribute

A stored attribute is physically stored in the database. A derived attribute is calculated when needed, though implementation choices can vary.

## 8. Key attributes

A key is an attribute or set of attributes used to identify entity instances.

For Student, roll number may uniquely identify a student.

A key attribute is commonly underlined in an ER diagram.

## 9. Types of keys

### Super key

A super key is any set of one or more attributes that uniquely identifies a row/entity instance.

Example: If `roll_no` is unique, then:
- `{roll_no}` is a super key.
- `{roll_no, name}` is also a super key, though it contains an unnecessary extra attribute.

### Candidate key

A candidate key is a minimal super key. It uniquely identifies a row, and no attribute can be removed while preserving uniqueness.

### Primary key

The candidate key selected as the main identifier is the primary key.

### Alternate key

Candidate keys not selected as the primary key are alternate keys.

### Composite key

A key made from more than one attribute.

Example: In Enrollment, the pair `(roll_no, course_id)` may identify one student-course enrollment.

### Foreign key

A foreign key is an attribute or set of attributes in one relation that refers to a candidate key—commonly the primary key—of another relation.

Example:
- `Student(roll_no, name)`
- `Enrollment(roll_no, course_id)`
- `Enrollment.roll_no` refers to `Student.roll_no`.

## 10. Key comparison

| Key | Meaning |
|---|---|
| Super key | Any unique identifier set |
| Candidate key | Minimal super key |
| Primary key | Chosen candidate key |
| Alternate key | Candidate key not chosen as primary |
| Composite key | Key containing multiple attributes |
| Foreign key | References a key in another relation |

## 11. Constraints

A constraint is a rule that data must obey.

Examples:
- Roll number must be unique.
- Student name must not be missing if it is mandatory.
- CGPA must remain within the allowed range.
- An enrollment should refer to an existing student and course.

Common relational constraints include:
- Domain constraint: values must belong to the allowed domain/type/range.
- Key constraint: key values must uniquely identify rows.
- Entity integrity: primary-key values cannot be NULL.
- Referential integrity: a foreign-key value must match a referenced key value, or be NULL where allowed.

## 12. Common misconceptions

- Every super key is not a candidate key; candidate keys must be minimal.
- A primary key is selected from candidate keys.
- A foreign key does not have to be unique.
- A composite attribute is different from a composite key.
- A multivalued attribute is not simply a comma-separated list in one cell in a well-designed relational mapping.
- A derived attribute does not always need to be stored.

## 13. Interview answer

> Attributes describe entity properties. They may be simple, composite, single-valued, multivalued, stored or derived. Keys identify entity instances, while constraints enforce correctness. A candidate key is a minimal super key, a primary key is the selected candidate key, and a foreign key creates a reference to another relation.

## 14. Quick revision

```text
Composite attribute → can be split
Multivalued attribute → can contain several values
Derived attribute → calculated from other data
Candidate key → minimal unique identifier
Primary key → chosen candidate key
Foreign key → reference to another table's key
```

## 15. Practice

1. Is a full address always a simple attribute? Explain.
2. Give one example of a multivalued attribute.
3. Why can age be derived from date of birth?
4. If `{roll_no}` is unique, is `{roll_no, name}` also a super key?
5. What makes a candidate key minimal?
6. Can a foreign key contain duplicate values?
7. Explain referential integrity with Enrollment.

[Next: Cardinality and Participation →](../10-Cardinality-and-Participation/README.md)
