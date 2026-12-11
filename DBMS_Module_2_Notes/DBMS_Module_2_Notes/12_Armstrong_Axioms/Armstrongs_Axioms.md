# 12. Armstrong's Axioms

## 12.1 What are they?

Armstrong's axioms are sound and complete inference rules for deriving
functional dependencies from a given FD set.

The three basic axioms are reflexivity, augmentation and transitivity.

## 12.2 Reflexivity

If `Y ⊆ X`, then `X -> Y`.

Examples: - `AB -> A` - `ABC -> BC`

The RHS is already contained in the LHS.

## 12.3 Augmentation

If `X -> Y`, then `XZ -> YZ` for any attribute set Z.

Example: - Given `A -> B` - Add C to both sides - `AC -> BC`

A useful derived consequence is that `AC -> B` also follows, because
`BC -> B` by reflexivity.

## 12.4 Transitivity

If `X -> Y` and `Y -> Z`, then `X -> Z`.

Example: - `EmpID -> DeptID` - `DeptID -> DeptName` - Therefore
`EmpID -> DeptName`

## 12.5 Common derived rules

### Union

If `X -> Y` and `X -> Z`, then `X -> YZ`.

Example: `A -> B` and `A -> C` imply `A -> BC`.

### Decomposition

If `X -> YZ`, then `X -> Y` and `X -> Z`.

### Pseudotransitivity

If `X -> Y` and `WY -> Z`, then `WX -> Z`.

## 12.6 A reliable method for yes/no questions

For "Given F, does `X -> Y` follow?" compute X+ under F. - If Y is
included, yes. - Otherwise, no.

Examples: - Given `A -> B`, does `A -> AB` follow? Yes: A is known by
reflexivity and B is given; use union. - Given `AB -> C`, does `A -> C`
follow? Not necessarily; B may be required. - Given `A -> B`, does
`AC -> B` follow? Yes, by augmentation followed by
decomposition/reflexivity.

## Interview questions and answers

**Q1. State Armstrong's axioms.**\
Reflexivity, augmentation and transitivity.

**Q2. Are union and decomposition basic axioms?**\
They are commonly used derived rules that can be proved from Armstrong's
axioms.

**Q3. How can you check a proposed FD?**\
Compute the closure of its LHS and see whether it contains the RHS.

## Cheat sheet

-   Reflexivity: subset on RHS.
-   Augmentation: add same attributes to both sides.
-   Transitivity: chain dependencies.
-   Union: same LHS, combine RHSs.
-   Decomposition: split RHS.
-   For uncertainty, use closure.

## Interview practice

Given `A -> B`, `B -> C`: 1. Does `A -> C` follow? **Yes,
transitivity.** 2. Does `AC -> BC` follow? **Yes, augmentation.** 3.
Does `AB -> C` follow? **Yes; A determines C, so AB also determines C.**
4. Does `B -> A` follow? **No, not from the given FDs alone.**
