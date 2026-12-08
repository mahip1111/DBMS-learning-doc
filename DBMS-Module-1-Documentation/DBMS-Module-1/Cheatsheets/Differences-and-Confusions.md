# Differences and Common Confusions

[← Module Home](../README.md)

## File system vs DBMS

| File system approach | DBMS |
|---|---|
| Separate application-managed files | Managed database environment |
| Duplication can be hard to control | Constraints and shared structure help control data |
| Relationships often handled in custom code | Relationships represented through database design |
| Concurrency/recovery often custom | DBMS provides mechanisms |

## Three schema levels

| External | Conceptual | Internal |
|---|---|---|
| User view | Overall logical design | Physical storage |
| What this user sees | What the whole database contains | How data is stored |

## Physical vs logical data independence

| Physical | Logical |
|---|---|
| Change internal schema | Change conceptual schema |
| Storage implementation | Logical structure |
| Usually easier | Usually harder |

## Entity vs attribute vs relationship

| Entity | Attribute | Relationship |
|---|---|---|
| Thing being described | Property of a thing | Connection between things |
| Student | Student name | Student enrolls in Course |

## Entity type vs entity instance

| Entity type | Entity instance |
|---|---|
| Category | One particular member |
| Student | Student with roll number 101 |

## Composite attribute vs composite key

| Composite attribute | Composite key |
|---|---|
| One property that can be split | Identifier made from multiple attributes |
| Address → street, city | (roll_no, course_id) |

## Super key vs candidate key

| Super key | Candidate key |
|---|---|
| Any unique attribute set | Minimal unique attribute set |
| May contain extra attributes | No unnecessary attribute can be removed |

## Candidate key vs primary key

| Candidate key | Primary key |
|---|---|
| Minimal possible identifier | Candidate key chosen as main identifier |
| There may be several | One primary key selection per table |

## Cardinality vs participation

| Cardinality | Participation |
|---|---|
| Maximum relationship count | Mandatory or optional participation |
| 1:1, 1:N, M:N | Total, partial |

## Strong vs weak entity

| Strong | Weak |
|---|---|
| Has own key | Owner key + partial key |
| Independently identifiable | Identification depends on owner |
| Single rectangle | Double rectangle |

## 1:N vs M:N mapping

| Relationship | Mapping |
|---|---|
| 1:N | Foreign key on the N-side |
| M:N | Separate junction table with foreign keys to both sides |

## 1:1 mapping trap

A foreign key alone does not guarantee 1:1. Without a uniqueness rule, several rows could reference the same row, creating 1:N behavior. Add `UNIQUE` when implementing a 1:1 relationship with a foreign key.
