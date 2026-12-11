# 8. Boyce--Codd Normal Form (BCNF)

## 8.1 Start with the rule

BCNF is stricter than 3NF.

A relation is in BCNF if, for every non-trivial FD `X -> Y`, X is a
superkey.

Easy language: every determinant of a non-trivial FD must be a superkey.

## 8.2 What is the determinant?

In `Teacher -> Course`, Teacher is the determinant (the LHS). It
determines Course.

## 8.3 Worked example

Relation `R(A,B,C,D)`\
FDs: - `A -> B` - `A -> C` - `C -> D`

Find A+: - Start `{A}` - Add B and C - C gives D - `A+ = {A,B,C,D}`

So A is a candidate key.

Check each FD: - `A -> B`: A is a superkey --- passes. - `A -> C`: A is
a superkey --- passes. - `C -> D`: C+ is `{C,D}`, not all attributes ---
violates BCNF.

Therefore the relation is not in BCNF.

## 8.4 The important 3NF vs BCNF difference

For every non-trivial FD `X -> A`:

-   3NF: X is a superkey **or** A is prime.
-   BCNF: X must be a superkey.

So a relation can be in 3NF but not BCNF.

Example: `R(A,B,C)` with `AB -> C` and `C -> B`. Candidate keys are AB
and AC. All attributes are prime. - `C -> B` passes 3NF because B is
prime. - It fails BCNF because C is not a superkey.

## 8.5 Common mistake

Do not say "the LHS must be a candidate key" as the formal BCNF test.
The standard condition is that the LHS must be a **superkey**. A
superkey may not be minimal.

## Interview questions and answers

**Q1. What is BCNF?**\
A relation is in BCNF if for every non-trivial functional dependency
`X -> Y`, X is a superkey.

**Q2. Can a relation be in 3NF but not BCNF?**\
Yes. 3NF permits a non-superkey determinant when the RHS is prime; BCNF
does not.

**Q3. Can a relation be in BCNF but not 3NF?**\
No. BCNF is stricter than 3NF, so BCNF implies 3NF.

**Q4. Which FD violates BCNF in the worked example?**\
`C -> D`, because C is not a superkey.

## Cheat sheet

-   BCNF = every non-trivial FD determinant is a superkey.
-   Use superkey, not necessarily candidate key, in the formal rule.
-   3NF has an extra allowance: RHS prime attribute.
-   BCNF implies 3NF; 3NF does not always imply BCNF.

## Interview practice

1.  `A -> B`, `B -> C` on R(A,B,C): candidate key A; `B -> C` violates
    BCNF.
2.  `A -> B`, `A -> C` on R(A,B,C): A is a key and both FDs pass BCNF.
3.  `AB -> C`, `C -> B`: in 3NF but not BCNF.
