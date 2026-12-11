# 7. Third Normal Form (3NF)

## 7.1 The intuition

3NF addresses certain transitive dependencies that create redundancy.

Example:

-   `EmpID -> DeptID`
-   `DeptID -> DeptName`

Knowing EmpID gives DeptID, and DeptID gives DeptName. The department
name is being stored repeatedly with employees.

## 7.2 Example

  EmpID   DeptID   DeptName
  ------- -------- ----------
  1       D1       CSE
  2       D1       CSE
  3       D2       ECE

If DeptName changes, multiple employee rows may need updating.

Decompose into:

Employee(EmpID, DeptID)\
Department(DeptID, DeptName)

Now each department name is stored once.

## 7.3 Formal 3NF condition

A relation is in 3NF if, for every non-trivial FD `X -> A`, at least one
of these holds:

1.  X is a superkey; OR
2.  A is a prime attribute.

This formal definition is safer than memorizing only "no transitive
dependency." The "no transitive dependency" phrase is a useful beginner
intuition for the common non-prime-to-non-prime pattern, but the formal
test handles more cases.

## 7.4 Example of 3NF allowing a dependency

Relation `R(A,B,C)` with: - `AB -> C` - `C -> B`

Candidate keys: - AB: AB determines C. - AC: C determines B, so AC
determines A, B, C.

Prime attributes: A, B, C.

For `C -> B`, C is not a superkey, but B is prime. Therefore this FD is
allowed by 3NF.

## Interview questions and answers

**Q1. What is 3NF?**\
For every non-trivial FD `X -> A`, X must be a superkey or A must be
prime. A relation must also satisfy the lower normal-form requirements.

**Q2. Can a relation be in 3NF but not BCNF?**\
Yes. For example, `R(A,B,C)` with `AB -> C` and `C -> B` has candidate
keys AB and AC. All attributes are prime, so it is in 3NF; C is not a
superkey, so it violates BCNF.

**Q3. Is every transitive dependency automatically a 3NF violation?**\
Not necessarily under the formal definition. Check the formal condition:
the determinant may be a superkey, or the RHS may be prime.

## Cheat sheet

For every non-trivial FD `X -> A`: - X superkey? 3NF condition passes. -
If not, is A prime? If yes, it still passes. - If neither, 3NF is
violated.

## Interview practice

For `R(A,B,C)`, FDs `AB -> C`, `C -> B`: 1. Candidate keys? **Answer:**
AB and AC. 2. Prime attributes? **Answer:** A, B, C. 3. 3NF? **Answer:**
Yes, because for `C -> B`, RHS B is prime. 4. BCNF? **Answer:** No,
because C is not a superkey.
