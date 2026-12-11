# 3. Super Keys, Candidate Keys, Prime and Non-Prime Attributes

## 3.1 Superkey

A superkey is an attribute set whose closure contains every attribute of
the relation.

If `R(A,B,C,D)` and `A+ = {A,B,C,D}`, then A is a superkey.

A superkey may contain unnecessary attributes.

## 3.2 Candidate key

A candidate key is a **minimal superkey**: it determines every
attribute, and removing any attribute from it means it no longer
determines the whole relation.

Example: - `R(A,B,C,D)` - `A -> B` - `C -> D`

`AC+ = {A,B,C,D}`, so AC is a superkey. - `A+ = {A,B}` --- not all
attributes. - `C+ = {C,D}` --- not all attributes.

Neither A nor C can be removed, so AC is a candidate key.

## 3.3 Superkey vs candidate key

If A is a candidate key, then AC is a superkey (assuming C is an
attribute of the relation), but AC is not a candidate key because C is
unnecessary.

Remember: every candidate key is a superkey, but not every superkey is a
candidate key.

## 3.4 Finding all candidate keys

A reliable approach:

1.  List all attributes that never appear on the RHS of any given FD.
    These must be included in every candidate key (under the given FD
    set).
2.  Compute the closure of that required set.
3.  If it does not cover the relation, add combinations of attributes
    that can complete it.
4.  Test minimality by removing attributes.
5.  Do not stop after finding one key: the question may ask for all
    candidate keys.

This RHS observation is a useful shortcut, not a complete key-finding
algorithm by itself.

## 3.5 Prime and non-prime attributes

-   Prime attribute: appears in at least one candidate key.
-   Non-prime attribute: appears in no candidate key.

Example: candidate keys are AB and AC. - Prime: A, B, C. - Non-prime: D,
if D is the remaining attribute and appears in no other candidate key.

## Worked example: multiple candidate keys

Relation `R(A,B,C)`\
FDs: `A -> B`, `B -> A`.

-   `A+ = {A,B}`; C is missing.
-   `B+ = {A,B}`; C is missing.
-   `AC+ = {A,B,C}`; AC is a candidate key.
-   `BC+ = {A,B,C}`; BC is a candidate key.

Candidate keys: AC and BC.\
Prime attributes: A, B, C.

## Interview questions and answers

**Q1. What is the difference between a superkey and a candidate key?**\
A superkey uniquely determines all attributes. A candidate key is a
minimal superkey with no unnecessary attribute.

**Q2. Can a relation have multiple candidate keys?**\
Yes. For example, if `A -> B` and `B -> A` in `R(A,B,C)`, both AC and BC
are candidate keys.

**Q3. Why is A not a candidate key in that example?**\
Because `A+ = {A,B}` and C is missing. A does not determine the complete
relation.

**Q4. What is a prime attribute?**\
An attribute that belongs to at least one candidate key.

## Cheat sheet

-   Superkey: closure contains all relation attributes.
-   Candidate key: minimal superkey.
-   Candidate key ⊆ superkey; the reverse is not always true.
-   Prime: in at least one candidate key.
-   Non-prime: in no candidate key.
-   Find **all** candidate keys, not just the first one.

## Interview practice

For `R(A,B,C,D)` with `A -> B`, `B -> A`, `C -> D`: 1. Candidate keys?
**Answer:** AC and BC. 2. Prime attributes? **Answer:** A, B, C. 3.
Non-prime attribute? **Answer:** D. 4. Is A alone a candidate key?
**Answer:** No; A+ = AB and C,D are missing.
