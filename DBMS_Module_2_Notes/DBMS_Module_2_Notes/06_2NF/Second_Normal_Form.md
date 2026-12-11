# 6. Second Normal Form (2NF)

## 6.1 The intuition

2NF deals with partial dependency.

A relation is in 2NF if: 1. It is already in 1NF. 2. No non-prime
attribute is partially dependent on any candidate key.

In simple terms: a non-prime attribute must not depend on only part of a
composite candidate key.

## 6.2 Worked example: not in 2NF

Relation: `Enrollment(StudentID, CourseID, StudentName)`\
Candidate key: `(StudentID, CourseID)`\
FD: `StudentID -> StudentName`

The key needs both StudentID and CourseID to identify an enrollment. But
StudentName is determined by StudentID alone.

So StudentName is partially dependent on the composite key. The relation
is not in 2NF.

## 6.3 Decomposition

Student table:

  StudentID   StudentName
  ----------- -------------
  101         Rahul
  102         Amit

Enrollment table:

  StudentID   CourseID
  ----------- ----------
  101         DBMS
  101         OS
  102         DBMS

StudentName is now stored with StudentID, where that fact belongs.

## 6.4 Full dependency example

If `(StudentID, CourseID) -> Grade` and neither StudentID alone nor
CourseID alone determines Grade, Grade depends on the whole key. This is
full functional dependency, not partial dependency.

## 6.5 Single-attribute candidate keys

Partial dependency cannot occur with a single-attribute candidate key,
because it has no proper subset that could determine a non-prime
attribute. Assuming the relation is in 1NF, this means it satisfies 2NF.

## Interview questions and answers

**Q1. What is 2NF?**\
A relation is in 2NF if it is in 1NF and every non-prime attribute is
fully functionally dependent on every candidate key; equivalently, there
is no partial dependency of a non-prime attribute on a candidate key.

**Q2. Why is the Enrollment example not in 2NF?**\
Because `StudentID -> StudentName`, while the candidate key is
`(StudentID, CourseID)`. StudentName depends on only part of that key.

**Q3. Can a relation with a single-attribute candidate key violate
2NF?**\
It cannot violate 2NF through partial dependency, because a
single-attribute key has no proper subset.

## Cheat sheet

-   2NF = 1NF + no partial dependency.
-   Check candidate keys first.
-   Check non-prime attributes.
-   For each composite candidate key, test whether a proper subset
    determines a non-prime attribute.
-   Do not confuse "one attribute is useful" with "both attributes are
    mutually dependent."

## Interview practice

Given key `(OrderID, ProductID)`: 1. `OrderID -> OrderDate`: **Partial
dependency; not 2NF**. 2. `(OrderID, ProductID) -> Quantity`, and
neither part alone determines Quantity: **Full dependency; no partial
dependency from this FD**. 3. Candidate key is only `EmployeeID`: **No
partial dependency can occur**.
