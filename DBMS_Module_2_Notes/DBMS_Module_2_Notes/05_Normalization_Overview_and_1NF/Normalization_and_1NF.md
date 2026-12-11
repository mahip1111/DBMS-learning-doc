# 5. Normalization and First Normal Form (1NF)

## 5.1 Why normalization exists

Normalization organizes relational data to reduce avoidable redundancy
and prevent anomalies.

Three common anomalies:

-   Update anomaly: the same fact is repeated in many rows and must be
    changed everywhere.
-   Insertion anomaly: a fact cannot be stored without also storing an
    unrelated fact.
-   Deletion anomaly: deleting one row accidentally removes another fact
    we wanted to keep.

Normalization is not simply "remove every repeated value." Repeated
values can be perfectly valid. The goal is to store each fact in an
appropriate place according to the dependencies.

## 5.2 1NF --- First Normal Form

Easy rule: each cell contains one atomic value for the chosen
attribute/domain; there should be no repeating groups or multi-valued
cell entries.

Not 1NF:

  StudentID   Courses
  ----------- --------------
  101         DBMS, OS, CN

The Courses cell contains multiple values.

A 1NF-style representation:

  StudentID   Course
  ----------- --------
  101         DBMS
  101         OS
  101         CN

Notice: Rahul's name or StudentID may repeat across rows. Repetition
alone does **not** violate 1NF.

## 5.3 What 1NF does not guarantee

1NF does not remove all redundancy. It does not guarantee the absence of
partial or transitive dependencies. Those are addressed by later normal
forms.

## Interview questions and answers

**Q1. What is normalization?**\
Normalization is the process of structuring relations to reduce
undesirable redundancy and avoid insertion, update and deletion
anomalies.

**Q2. What is 1NF?**\
A relation is in 1NF when each attribute value is atomic for the
intended domain and there are no repeating groups or multi-valued cells.

**Q3. If a student's name repeats in several rows, does that violate
1NF?**\
No. 1NF concerns values within cells and repeating groups, not whether
the same value appears in multiple rows.

## Cheat sheet

-   1NF = First Normal Form.
-   One cell should hold one atomic value.
-   `DBMS, OS, CN` in one cell is a typical violation.
-   Repeated StudentName values across rows can still be 1NF.
-   1NF alone does not eliminate redundancy or anomalies.

## Interview practice

1.  A phone column stores `111, 222` in one cell. **Answer:** Not 1NF
    under the usual atomic-value model.
2.  Rahul appears in three rows, one per course. **Answer:** This
    repetition alone does not violate 1NF.
3.  Does 1NF mean there is no redundancy? **Answer:** No.
