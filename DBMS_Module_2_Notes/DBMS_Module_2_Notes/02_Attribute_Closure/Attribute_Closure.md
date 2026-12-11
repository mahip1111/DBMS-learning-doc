# 2. Attribute Closure

## 2.1 What is closure?

The closure of an attribute set X, written `X+`, is the set of all
attributes that can be determined from X using the given functional
dependencies.

Think of it as: start with what you know, repeatedly apply every FD
whose entire LHS is already known, and collect everything you can
derive.

## 2.2 Worked example

Relation: `R(A,B,C,D)`\
FDs: - `A -> B` - `B -> C` - `AC -> D`

Find `A+`.

1.  Start: `A+ = {A}`.
2.  `A -> B` applies, so add B: `{A,B}`.
3.  `B -> C` applies, so add C: `{A,B,C}`.
4.  `AC -> D` applies because both A and C are present. Add D.

Therefore `A+ = {A,B,C,D}`.

## 2.3 Closure of a set

For `AC+`, start with both attributes: `{A,C}`. Apply all eligible FDs
until no new attribute can be added.

Important: for `AB -> C`, both A and B must be present. Having only A is
not enough.

## 2.4 Why closure matters

Closure helps us: - test whether an FD follows from a set of FDs; - find
superkeys and candidate keys; - test BCNF; - test redundant FDs in a
minimal cover; - reason about lossless decomposition.

## 2.5 Testing an FD with closure

To test whether `X -> Y` follows from F, compute `X+` under F.

-   If every attribute of Y is in `X+`, the FD follows.
-   Otherwise, it does not follow.

Example: Given `A -> B` and `B -> C`, test `A -> C`.\
`A+ = {A,B,C}`, so yes, `A -> C` follows.

## Interview questions and answers

**Q1. What is attribute closure?**\
It is the set of all attributes functionally determined by a given
attribute set under a specified set of FDs.

**Q2. How do you test whether X is a superkey?**\
Compute `X+`. If it contains every attribute of the relation, X is a
superkey.

**Q3. Does `AB -> C` imply `A -> C`?**\
Not necessarily. The FD says A and B together determine C. Compute `A+`;
unless C can be derived without B, the implication does not hold.

## Cheat sheet

-   Start closure with the attributes in the set.
-   Apply an FD only when its complete LHS is already in the closure.
-   Repeat until no new attributes can be added.
-   `X+ = all relation attributes` means X is a superkey.
-   To test `X -> Y`, check whether `Y ⊆ X+`.

## Interview practice

Given `R(A,B,C,D)` and FDs `A -> B`, `B -> C`, `CD -> D`: 1. Find `A+`.
**Answer:** `{A,B,C}`. 2. Is A a superkey? **Answer:** No, D is missing.
3. Does `A -> C` follow? **Answer:** Yes. 4. Does `A -> D` follow?
**Answer:** No.
