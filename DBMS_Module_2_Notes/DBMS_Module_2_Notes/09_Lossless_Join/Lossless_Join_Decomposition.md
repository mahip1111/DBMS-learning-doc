# 9. Lossless-Join Decomposition

## 9.1 What is decomposition?

Decomposition means splitting one relation into smaller relations, often
to reduce redundancy.

Example: `Student(StudentID, StudentName, DeptID, DeptName)` can be
decomposed into: - `Student(StudentID, StudentName, DeptID)` -
`Department(DeptID, DeptName)`

## 9.2 What does lossless mean?

A decomposition is lossless if joining the decomposed relations
reconstructs exactly the original relation: no original tuples are lost
and no spurious (fake) tuples are added.

## 9.3 Easy example

R1(StudentID, Name):

  StudentID   Name
  ----------- -------
  101         Rahul
  102         Amit

R2(StudentID, Branch):

  StudentID   Branch
  ----------- --------
  101         CSE
  102         ECE

The common attribute is StudentID. Joining on StudentID reconstructs the
original pairings.

## 9.4 Lossy example

Original:

  Student   Course
  --------- --------
  Rahul     DBMS
  Amit      OS

Split into: - R1(Student): Rahul, Amit - R2(Course): DBMS, OS

There is no common attribute to preserve the pairings. A Cartesian-style
combination can create Rahul-OS and Amit-DBMS, which were not original
tuples. These are spurious tuples, so the decomposition is lossy.

## 9.5 Binary decomposition test

For a decomposition of R into R1 and R2, let `X = R1 ∩ R2`. The
decomposition is lossless with respect to F if:

-   `X -> R1` is in F+, OR
-   `X -> R2` is in F+.

Equivalently, the common attributes functionally determine all
attributes of at least one component.

## 9.6 Example of a lossy split despite a common attribute

R(A,B,C), FDs: `A -> B`.\
Decompose into R1(A,B) and R2(B,C). Common attribute is B.

Given rows `(1,X,P)` and `(2,X,Q)`, both project to: - R1: `(1,X)`,
`(2,X)` - R2: `(X,P)`, `(X,Q)`

Joining on B creates four combinations, including spurious rows. Since B
does not determine R1 or R2, the split is lossy.

## Interview questions and answers

**Q1. What is lossless decomposition?**\
A decomposition is lossless if the natural join of the decomposed
relations gives exactly the original relation, without losing tuples or
introducing spurious tuples.

**Q2. Is a common attribute alone enough to guarantee losslessness?**\
No. The common attributes must functionally determine all attributes of
at least one decomposed relation.

**Q3. What is a spurious tuple?**\
A tuple created by joining decomposed relations that was not present in
the original relation.

## Cheat sheet

-   Lossless = exact reconstruction.
-   Lossy = missing or spurious tuples.
-   For binary decomposition, common attributes must determine one
    component.
-   Common attribute by itself is not enough.
-   Test the FD condition using F+ or closure.

## Interview practice

1.  R(A,B,C), split R1(A,B), R2(A,C), FDs `A -> B`, `B -> C`:
    **Lossless**, because A determines B and also determines C
    transitively.
2.  R(A,B,C), split R1(A,B), R2(B,C), FD `A -> B`: **Lossy**, because B
    does not determine either component.
3.  StudentID is common and `StudentID -> DeptID, StudentName`
    determines the component containing those attributes: **Lossless for
    that binary split**.
