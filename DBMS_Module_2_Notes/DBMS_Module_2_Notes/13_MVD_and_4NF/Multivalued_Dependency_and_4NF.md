# 13. Multivalued Dependency (MVD) and Fourth Normal Form (4NF)

## 13.1 FD vs MVD

FD `A -> B`: each A value determines one B value.

MVD `A ->> B`: for a given A, there may be a set of B values that is
independent of the remaining attributes of the relation.

The double arrow is important: `->>`.

## 13.2 Independent lists example

Suppose a student has: - hobbies: Cricket, Music - languages: English,
Hindi

If hobbies and languages are independent, the relation may contain all
combinations:

  Student   Hobby     Language
  --------- --------- ----------
  Rahul     Cricket   English
  Rahul     Cricket   Hindi
  Rahul     Music     English
  Rahul     Music     Hindi

This represents: - `Student ->> Hobby` - `Student ->> Language`

The four rows are the cross product of two hobbies and two languages.

## 13.3 Decomposition

StudentHobby:

  Student   Hobby
  --------- ---------
  Rahul     Cricket
  Rahul     Music

StudentLanguage:

  Student   Language
  --------- ----------
  Rahul     English
  Rahul     Hindi

This stores each independent list separately.

## 13.4 Formal 4NF rule

A relation is in 4NF if, for every non-trivial MVD `X ->> Y`, X is a
superkey.

A non-trivial MVD is one where Y is not a subset of X and X union Y is
not the entire relation's attribute set (equivalently, the complementary
attributes are not merely empty in the usual definition).

Important correction: - The presence of an MVD alone does not
automatically violate 4NF. - A non-trivial MVD whose determinant is not
a superkey violates 4NF. - A two-column relation such as
Student(Student, Phone) can have `Student ->> Phone`; under the usual
MVD definition this is trivial because there are no remaining attributes
outside Student and Phone. It does not by itself violate 4NF. - The
classic 4NF problem appears with independent multi-valued facts, such as
Phone and Hobby in one relation.

## 13.5 Decomposition

For a non-trivial MVD `X ->> Y` that violates 4NF, decompose R into: -
`R1(X,Y)` - `R2(X, R - Y)`

For Student, Hobby, Language: - R1(Student, Hobby) - R2(Student,
Language)

## Interview questions and answers

**Q1. What is an MVD?**\
An MVD `X ->> Y` means that for each X value, the set of Y values is
independent of the remaining attributes of the relation.

**Q2. What is 4NF?**\
A relation is in 4NF if every non-trivial MVD has a superkey as its
determinant.

**Q3. Does every MVD violate 4NF?**\
No. Only a non-trivial MVD with a determinant that is not a superkey
violates 4NF.

**Q4. What is the common source of 4NF redundancy?**\
Two or more independent multi-valued facts stored in the same relation,
causing combinations/cross-product rows.

## Cheat sheet

-   FD uses single arrow: `->`.
-   MVD uses double arrow: `->>`.
-   Independent lists can create cross-product rows.
-   4NF: every non-trivial MVD determinant must be a superkey.
-   MVD presence alone does not automatically mean 4NF violation.

## Interview practice

1.  Student has independent hobbies and languages in one table.
    **Answer:** MVDs; usually violates 4NF if Student is not a superkey.
2.  Student has only Student and Phone columns. **Answer:**
    `Student ->> Phone` is trivial in this two-attribute relation; it
    does not itself violate 4NF.
3.  Employee has independent skills and projects in one relation.
    **Answer:** `Employee ->> Skill` and `Employee ->> Project`;
    decompose into EmployeeSkill and EmployeeProject.
