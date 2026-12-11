# 10. Dependency-Preserving Decomposition

## 10.1 The intuition

After splitting a relation, can we still check the original functional
dependencies by looking at the smaller relations individually, without
joining them back together?

If yes, the decomposition is dependency preserving.

## 10.2 Easy example

Original relation `R(A,B,C)`\
FDs: - `A -> B` - `B -> C`

Decomposition: - R1(A,B) - R2(B,C)

Both original dependencies are directly checkable: - `A -> B` in R1 -
`B -> C` in R2

So it is dependency preserving.

## 10.3 Example that is not dependency preserving

Same original FDs: - `A -> B` - `B -> C`

Decompose into: - R1(A,B) - R2(A,C)

`A -> B` can be checked in R1. But `B -> C` is not contained in either
component. It may follow through the combined constraints, but it cannot
be checked by inspecting one component alone. This decomposition is not
dependency preserving.

## 10.4 Formal idea

Project the FD set onto each decomposed relation, then take the union of
those projected dependencies. The decomposition is dependency preserving
if that union implies every original FD.

Do not rely only on whether the original FD appears literally in one
table; projected dependencies and implication matter.

## 10.5 Lossless vs dependency preserving

  -----------------------------------------------------------------------
  Property                            Main question
  ----------------------------------- -----------------------------------
  Lossless                            Does joining reconstruct exactly
                                      the original relation?

  Dependency preserving               Can the original constraints be
                                      enforced without joining the
                                      decomposed relations?
  -----------------------------------------------------------------------

A decomposition can be lossless but not dependency preserving.

## Interview questions and answers

**Q1. What is dependency preservation?**\
A decomposition is dependency preserving if all original functional
dependencies can be enforced by checking the decomposed relations
individually, without performing joins.

**Q2. Is dependency preservation the same as lossless join?**\
No. Lossless join concerns reconstruction of data; dependency
preservation concerns enforcing constraints.

**Q3. Which property is generally mandatory in a good decomposition?**\
Lossless join is essential to avoid information loss or spurious tuples.
Dependency preservation is highly desirable because it makes constraints
easier to enforce.

## Cheat sheet

-   Lossless = data reconstructs correctly.
-   Dependency preserving = constraints remain locally enforceable.
-   Check projected FDs, not merely table names.
-   A decomposition may be lossless but not dependency preserving.

## Interview practice

For FDs `A -> B`, `B -> C`: 1. Decompose into AB and BC: **Dependency
preserving**. 2. Decompose into AB and AC: **Not dependency preserving**
under the projected-FD test; `B -> C` is not locally enforceable.
