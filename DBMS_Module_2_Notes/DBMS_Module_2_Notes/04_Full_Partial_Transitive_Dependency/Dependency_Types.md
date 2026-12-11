# 4. Full, Partial and Transitive Dependency

## 4.1 Full functional dependency

A non-trivial FD `X -> Y` is fully dependent when no proper subset of X
can still determine Y.

Example: `(StudentID, CourseID) -> Grade`

If neither `StudentID -> Grade` nor `CourseID -> Grade` holds, Grade
depends on the whole composite key. This is full functional dependency.

## 4.2 Partial dependency

A partial dependency occurs when a non-prime attribute depends on only a
proper part of a composite candidate key.

Example: - Candidate key: `(StudentID, CourseID)` -
`StudentID -> StudentName`

The full key includes StudentID and CourseID, but StudentName needs only
StudentID. CourseID is unnecessary for determining the name.

That is partial dependency.

Another example: - Candidate key: `(OrderID, ProductID)` -
`OrderID -> OrderDate`

OrderDate depends on only one part of the composite key.

## 4.3 Transitive dependency

A transitive dependency is an indirect dependency through another
attribute.

Example: - `EmpID -> DeptID` - `DeptID -> DeptName`

Therefore `EmpID -> DeptName` follows transitively.

If EmpID is the key and DeptID and DeptName are non-prime, this is the
classic pattern that violates 3NF.

## 4.4 Compare them

  ----------------------------------------------------------------------------------
  Type                    Easy question to ask    Example
  ----------------------- ----------------------- ----------------------------------
  Full                    Does the whole          `(StudentID, CourseID) -> Grade`
                          composite key matter?   

  Partial                 Does only part of the   `StudentID -> StudentName`
                          composite key determine 
                          a non-prime attribute?  

  Transitive              Does a non-key          `DeptID -> DeptName`
                          attribute determine     
                          another non-prime       
                          attribute?              
  ----------------------------------------------------------------------------------

## Interview questions and answers

**Q1. What is partial dependency?**\
It occurs when a non-prime attribute depends on a proper subset of a
composite candidate key rather than the whole key.

**Q2. Can partial dependency occur with a single-attribute candidate
key?**\
No. There is no proper non-empty subset of a single-attribute key that
can create this kind of partial dependency.

**Q3. What is full functional dependency?**\
The dependent attribute requires the entire determinant; no proper
subset of the determinant is sufficient.

**Q4. What is transitive dependency?**\
An indirect dependency such as `A -> B` and `B -> C`, which gives
`A -> C`.

## Cheat sheet

-   Full: whole composite key is needed.
-   Partial: proper subset of a composite key determines a non-prime
    attribute.
-   Transitive: indirect dependency through another attribute.
-   Partial dependency is the central issue addressed by 2NF.
-   The classic non-prime-to-non-prime transitive pattern is addressed
    by 3NF.

## Interview practice

1.  Key `(OrderID, ProductID)`, FD `OrderID -> OrderDate`: **Partial
    dependency**.
2.  Key `(StudentID, CourseID)`, FD `(StudentID, CourseID) -> Grade`,
    and neither part alone determines Grade: **Full dependency**.
3.  `EmpID -> DeptID`, `DeptID -> DeptName`: **Transitive dependency**
    from EmpID to DeptName.
