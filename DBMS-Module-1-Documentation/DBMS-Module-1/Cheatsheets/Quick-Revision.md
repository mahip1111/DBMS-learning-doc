# ⚡ Module 1 — Quick Revision

[← Module Home](../README.md)

## The entire module in one flow

```text
Real-world requirements
        ↓
Data Modeling = database blueprint
        ↓
Field → Record → File → Database
        ↓
File-processing problems
        ↓
DBMS manages data centrally and safely
        ↓
Three levels: External → Conceptual → Internal
        ↓
Data independence
        ↓
DBMS components + database languages
        ↓
Data associations + data model families
        ↓
ER Model: Entity + Attribute + Relationship
        ↓
Keys + Constraints
        ↓
Cardinality + Participation
        ↓
Strong and Weak Entities
        ↓
ER Diagram → Relational Tables
```

## 1. Definitions in one line

| Term | Remember |
|---|---|
| Data model | Blueprint describing structure, relationships and rules |
| Field | One data item |
| Record | Related fields describing one entity instance |
| File | Collection of related records |
| Database | Organized collection of related data |
| DBMS | Software to define, create, query and manage databases |
| Entity | Object/concept about which data is stored |
| Attribute | Property describing an entity |
| Relationship | Meaningful connection between entities |
| Key | Attribute(s) used to identify records |
| Constraint | Rule data must obey |
| Data independence | Change one schema level without forcing higher-level changes |

## 2. Three-level architecture

```text
External   → user-specific view
Conceptual → complete logical database
Internal   → physical storage
```

- Physical data independence: internal change should not affect conceptual structure.
- Logical data independence: conceptual change should not unnecessarily affect external views.

## 3. Database languages

| Type | Purpose | Commands |
|---|---|---|
| DDL | Define structure | CREATE, ALTER, DROP |
| DML | Modify data | INSERT, UPDATE, DELETE |
| DQL | Retrieve data | SELECT |
| DCL | Permissions | GRANT, REVOKE |
| TCL | Transactions | COMMIT, ROLLBACK |

## 4. Attribute types

| Type | Meaning | Example |
|---|---|---|
| Simple | Treated as indivisible | Roll number |
| Composite | Has components | Address |
| Single-valued | One value per entity | Date of birth |
| Multivalued | Multiple values | Phone numbers |
| Stored | Stored directly | Date of birth |
| Derived | Calculated | Age |

## 5. Keys

```text
Super key     = any unique identifier set
Candidate key = minimal super key
Primary key   = selected candidate key
Alternate key = candidate key not selected
Composite key = key with multiple attributes
Foreign key   = references another table's key
```

## 6. Cardinality and participation

```text
1:1 = one-to-one
1:N = one-to-many
N:1 = many-to-one
M:N = many-to-many

Total participation  = mandatory
Partial participation = optional
```

Remember: cardinality is about the maximum; participation is about whether participation is compulsory.

## 7. Strong vs weak

| Strong | Weak |
|---|---|
| Has own key | Needs owner key + partial key |
| Identified independently | Depends on owner for identification |
| Single rectangle | Double rectangle |

## 8. ER-to-table mapping rules

| ER concept | Mapping |
|---|---|
| Strong entity | Table |
| Composite attribute | Component columns |
| Multivalued attribute | Separate table |
| Derived attribute | Usually calculate |
| 1:1 | FK on one side + UNIQUE |
| 1:N | FK on N-side |
| M:N | Junction table |
| Weak entity | Owner key + partial key |

## 9. Common confusions

- Attribute vs relationship: describes one entity vs connects entities.
- Entity type vs entity instance: category vs one member.
- Composite attribute vs composite key: divisible property vs multi-column identifier.
- Super key vs candidate key: any unique set vs minimal unique set.
- Cardinality vs participation: maximum count vs mandatory/optional.
- 1:N vs M:N: one parent can have many children vs many on both sides.
- Weak entity: identification-dependent, not unimportant.

## 10. Last-minute self-test

Can you explain, without looking:
- Why a DBMS is needed?
- The three schema levels?
- Physical vs logical data independence?
- DDL, DML, DQL, DCL and TCL?
- Entity, attribute and relationship?
- All attribute types?
- Super, candidate, primary and foreign keys?
- 1:1, 1:N and M:N?
- Total vs partial participation?
- Strong vs weak entities?
- The mapping rules for 1:1, 1:N and M:N?
