# DBMS Module 2 --- Complete Learning Notes

These notes follow the teaching sequence used in our lessons: simple
Hinglish explanations first, then formal definitions, worked examples,
interview answers, practice questions, and a quick cheat sheet.

## Topic map

1.  Functional Dependency (FD), trivial and non-trivial FD
2.  Attribute closure
3.  Super keys, candidate keys, prime and non-prime attributes
4.  Full, partial and transitive dependency
5.  Normalization overview and 1NF
6.  2NF
7.  3NF
8.  BCNF and 3NF vs BCNF
9.  Lossless-join decomposition
10. Dependency-preserving decomposition
11. Minimal cover and extraneous attributes
12. Armstrong's axioms
13. Multivalued dependency (MVD) and 4NF

## How to study

-   First understand the intuition and examples.
-   Then learn the formal rule.
-   Dry-run every closure instead of guessing.
-   Attempt the interview questions before reading the answer key.
-   Revisit each topic's cheat sheet before exams/interviews.

## Important correction to remember

A relation can have an MVD such as `Student ->> Phone` and still be in
4NF. 4NF is violated only when there is a **non-trivial** MVD whose
determinant is not a superkey. A second independent multivalued
attribute is a common way this redundancy becomes visible, but the
formal test is the non-trivial-MVD/superkey condition.
