# 1. Functional Dependency (FD)

## 1.1 Start with the intuition

Suppose a college database stores `StudentID` and `StudentName`.

  StudentID   StudentName
  ----------- -------------
  101         Rahul
  102         Amit

If StudentID is known, the corresponding student name is determined. We
write:

`StudentID -> StudentName`

The arrow means: the value(s) on the left uniquely determine the
value(s) on the right, in every valid state of the relation.

## 1.2 Formal definition

For a relation R, `X -> Y` holds if any two tuples that agree on all
attributes in X must also agree on all attributes in Y.

-   X: determinant / left-hand side (LHS)
-   Y: dependent attributes / right-hand side (RHS)

An FD is a rule about the data model, not merely a pattern seen in a few
sample rows.

## 1.3 More examples

-   `RollNo -> StudentName`
-   `EmployeeID -> EmployeeName, DepartmentID`
-   `(StudentID, CourseID) -> Grade`

A composite determinant is allowed. For example, a student's grade may
depend on both the student and the course.

## 1.4 Trivial and non-trivial FD

### Trivial FD

`X -> Y` is trivial when every attribute in Y is already contained in X;
formally, `Y ⊆ X`.

Examples: - `AB -> A` - `ABC -> BC` - `AB -> AB`

Why? The RHS is already known as part of the LHS. No extra information
is being determined.

### Non-trivial FD

`X -> Y` is non-trivial when at least one attribute on the RHS is not in
the LHS; formally, `Y ⊄ X`.

Examples: - `A -> B` - `AB -> D` - `ABC -> DE`

A dependency can be partially trivial too. For example, `AB -> AC` is
non-trivial because C is not in AB, even though A appears on both sides.

## 1.5 Determinant

In `A -> B`, A is the determinant because A determines B. In
`DeptID -> DeptName`, DeptID is the determinant.

## Interview questions and answers

**Q1. What is a functional dependency?**\
A functional dependency `X -> Y` means that each value of X is
associated with exactly one value of Y in every valid instance of the
relation. In other words, if two rows have the same X values, they must
have the same Y values.

**Q2. What is a trivial FD?**\
An FD `X -> Y` is trivial if Y is a subset of X, such as `AB -> A`. It
is guaranteed by attribute containment.

**Q3. Is `ABC -> DB` trivial?**\
No. B is already on the left, but D is not. Since the entire RHS is not
a subset of the LHS, the FD is non-trivial.

## Cheat sheet

-   `X -> Y`: X determines Y.
-   Trivial: `Y ⊆ X`.
-   Non-trivial: `Y ⊄ X`.
-   LHS is called the determinant.
-   FDs describe rules that must hold for all valid data, not accidental
    sample-data patterns.

## Interview practice

1.  Is `AB -> B` trivial? **Answer:** Yes, because B is contained in AB.
2.  Is `AB -> CD` trivial? **Answer:** No, C and D are not contained in
    AB.
3.  Is `ABC -> DB` trivial? **Answer:** No, D is outside the LHS.
4.  If `StudentID -> StudentName`, what is the determinant? **Answer:**
    StudentID.
