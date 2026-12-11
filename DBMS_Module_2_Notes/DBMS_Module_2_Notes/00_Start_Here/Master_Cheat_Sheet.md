# DBMS Module 2 --- Master Cheat Sheet

  -----------------------------------------------------------------------
  Topic                               Remember
  ----------------------------------- -----------------------------------
  FD                                  `X -> Y`: X determines Y

  Trivial FD                          `Y ⊆ X`

  Closure                             `X+`: everything derivable from X

  Superkey                            Closure contains all relation
                                      attributes

  Candidate key                       Minimal superkey

  Prime attribute                     Appears in at least one candidate
                                      key

  Full dependency                     Whole determinant is needed

  Partial dependency                  Non-prime attribute depends on part
                                      of composite key

  Transitive dependency               Indirect dependency through another
                                      attribute

  1NF                                 Atomic cell values; no repeating
                                      groups

  2NF                                 1NF + no partial dependency of
                                      non-prime attributes

  3NF                                 For each non-trivial `X -> A`: X
                                      superkey OR A prime

  BCNF                                For each non-trivial `X -> Y`: X
                                      superkey

  Lossless                            Join reconstructs exactly; no
                                      spurious tuples

  Dependency preserving               Original FDs can be enforced from
                                      projections without joins

  Minimal cover                       Single RHS, no extraneous LHS
                                      attributes, no redundant FDs

  Armstrong                           Reflexivity, Augmentation,
                                      Transitivity

  MVD                                 `X ->> Y`: Y-values independent of
                                      remaining attributes

  4NF                                 Every non-trivial MVD determinant
                                      is a superkey
  -----------------------------------------------------------------------

## High-value procedures

### Test an FD `X -> Y`

Compute `X+`. If `Y ⊆ X+`, the FD follows.

### Test a superkey

Compute `X+`. If it contains all relation attributes, X is a superkey.

### Test a candidate key

It must be a superkey, and no proper subset can still be a superkey.

### Test BCNF

For each non-trivial FD, check whether its LHS is a superkey.

### Test 3NF

For each non-trivial FD `X -> A`, check: X superkey OR A prime.

### Test redundant FD `X -> Y`

Temporarily remove it; compute X+ using the remaining FDs. If Y is still
included, it is redundant.

### Test binary lossless decomposition

For R1 and R2, let X = common attributes. Check whether X determines all
attributes of R1 or all attributes of R2 under F+.

## Common traps

1.  Repeated values across rows do not automatically violate 1NF.
2.  A composite-key FD `AB -> C` does not imply `A -> C` or `B -> C`.
3.  Find all candidate keys; do not stop at the first one.
4.  3NF allows a non-superkey determinant when the RHS is prime; BCNF
    does not.
5.  A common attribute alone does not guarantee lossless join.
6.  Lossless join and dependency preservation are different properties.
7.  When testing `AB -> C`, calculate `(AB)+`, not automatically A+.
8.  MVD presence alone does not violate 4NF; use the formal
    non-trivial-MVD/superkey test.
