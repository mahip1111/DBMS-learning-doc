# 11. Minimal Cover and Extraneous Attributes

## 11.1 Why do we need a minimal cover?

An FD set may contain: - multiple attributes on the RHS; - unnecessary
attributes on the LHS; - redundant dependencies.

A minimal cover is an equivalent, simplified FD set with no extraneous
attributes and no redundant FDs.

## 11.2 Standard steps

1.  Split every RHS so each FD has one attribute on the RHS.
2.  Remove extraneous attributes from LHSs.
3.  Remove redundant FDs.

Some textbooks combine or reorder checks, but the goal is the same:
preserve equivalence while simplifying.

## 11.3 Step 1: split RHS

`A -> BC` becomes: - `A -> B` - `A -> C`

`AB -> CD` becomes: - `AB -> C` - `AB -> D`

## 11.4 Step 2: extraneous LHS attribute

Given: - `AB -> C` - `A -> C`

B is extraneous in `AB -> C`, because A alone already determines C.

So `AB -> C` can be reduced to `A -> C`.

To test whether an LHS attribute is extraneous in `X -> A`, remove that
attribute from X and compute the closure using the appropriate FD set.
If the remaining LHS still determines the RHS, the removed attribute was
extraneous.

## 11.5 Step 3: redundant FD

Given: - `A -> B` - `B -> C` - `A -> C`

The FD `A -> C` is redundant because it follows from the first two.

To test whether an FD `X -> Y` is redundant: 1. Temporarily remove it
from the FD set. 2. Compute `X+` using the remaining FDs. 3. If Y is
still contained in the closure, the FD is redundant.

Important: if testing `A -> D`, compute A+; if testing `AB -> C`,
compute AB+. It is not always A+.

## 11.6 Worked example

Given: - `A -> BC` - `B -> C` - `C -> D` - `A -> B`

Split: - `A -> B` - `A -> C` - `B -> C` - `C -> D` - `A -> B`

Remove duplicate `A -> B`.\
`A -> C` is redundant because `A -> B` and `B -> C` imply it.

Minimal cover: - `A -> B` - `B -> C` - `C -> D`

## 11.7 Example where a dependency is NOT redundant

Given: - `AB -> C` - `C -> D` - `A -> D`

To test `A -> D`, remove it and compute A+ using: - `AB -> C` - `C -> D`

Start with `{A}`. B is unavailable, so `AB -> C` cannot apply. C is
unavailable, so `C -> D` cannot apply. Thus D is not in A+. `A -> D` is
necessary.

## Interview questions and answers

**Q1. What is a minimal cover?**\
An equivalent FD set in which each FD has a single RHS attribute, no LHS
attribute is extraneous, and no FD is redundant.

**Q2. How do you test a redundant FD `X -> Y`?**\
Remove it temporarily and compute X+ under the remaining FDs. If Y is
still included, the FD is redundant.

**Q3. Is A always the closure to compute?**\
No. Compute the closure of the exact LHS being tested. For `AB -> C`,
compute `(AB)+`.

## Cheat sheet

-   Split RHS.
-   Remove extraneous LHS attributes.
-   Remove redundant FDs.
-   Test redundancy by removing the FD and calculating the closure of
    its LHS.
-   Do not remove an FD merely because it "looks implied"; prove it with
    closure.

## Interview practice

1.  `A -> BC`, `B -> C`: **Minimal cover:** `A -> B`, `B -> C`.
2.  `AB -> C`, `A -> C`, `C -> D`: **Minimal cover:** `A -> C`,
    `C -> D`; B is extraneous in the first FD, then duplicate/redundant
    `A -> C` is removed.
3.  `AB -> C`, `C -> D`, `A -> D`: **All three are needed**; A alone
    cannot use `AB -> C`.
