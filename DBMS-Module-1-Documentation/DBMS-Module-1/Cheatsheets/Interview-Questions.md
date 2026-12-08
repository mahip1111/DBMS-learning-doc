# DBMS Module 1 — Interview Questions and Answers

[← Module Home](../README.md)

## Fundamentals

### 1. What is a data model?
A data model describes the structure of a database, the relationships among data and the constraints that data must follow. It acts as a blueprint before implementation.

### 2. What is the difference between a field, record and file?
A field is one data item. A record groups related fields describing one entity instance. A file groups related records.

### 3. What is a DBMS?
A DBMS is software used to define, create, retrieve, update and manage databases. It also provides facilities for integrity, security, concurrency and recovery.

### 4. Why is a DBMS preferred over independent files?
A DBMS helps manage redundancy, inconsistency, data isolation, integrity, security, concurrent access and recovery in a controlled way.

## Architecture

### 5. Explain the three-level architecture.
External level provides user-specific views, conceptual level describes the complete logical database, and internal level describes physical storage.

### 6. What is physical data independence?
It is the ability to change physical storage details without changing the conceptual schema.

### 7. What is logical data independence?
It is the ability to change the conceptual schema without requiring unnecessary changes to external views. It is generally harder than physical data independence.

## DBMS components and languages

### 8. What does a query processor do?
It handles queries by parsing/validating them and coordinating an execution strategy.

### 9. Differentiate DDL and DML.
DDL defines database structures; DML changes stored data.

### 10. Classify CREATE, INSERT, SELECT, GRANT and COMMIT.
CREATE—DDL; INSERT—DML; SELECT—DQL (often grouped under DML in some classifications); GRANT—DCL; COMMIT—TCL.

## ER model

### 11. What is an entity?
A distinguishable object or concept about which data is stored.

### 12. What is an attribute?
A property describing an entity.

### 13. What is a relationship?
A meaningful association among entities.

### 14. What is a multivalued attribute?
An attribute that can have multiple values for one entity instance, such as multiple phone numbers.

### 15. What is a derived attribute?
An attribute calculated from other data, such as age derived from date of birth.

## Keys and constraints

### 16. What is a candidate key?
A minimal super key: it uniquely identifies a row and has no unnecessary attribute.

### 17. What is the difference between a primary key and a foreign key?
A primary key identifies rows in its own table. A foreign key refers to a key in another table.

### 18. Can a foreign key contain duplicates?
Yes. In a 1:N relationship, many rows on the N-side can reference the same row on the 1-side.

### 19. What is referential integrity?
It ensures a foreign-key reference points to an existing referenced key value, subject to the allowed NULL rules.

## Cardinality and entities

### 20. Differentiate cardinality and participation.
Cardinality describes maximum relationship counts; participation describes whether involvement is mandatory or optional.

### 21. What is total participation?
Every entity instance must participate in at least one relationship instance.

### 22. What is a weak entity?
An entity that lacks a complete key of its own and is identified using an owner entity's key plus a partial key.

## Mapping

### 23. How do you map a 1:N relationship?
Place the primary key of the one-side entity as a foreign key in the many-side table.

### 24. How do you map an M:N relationship?
Create a junction table containing foreign keys to both entity tables. Their combination often forms the primary key.

### 25. How do you map a multivalued attribute?
Create a separate table containing the owner entity's key and the multivalued value.

### 26. How do you map a weak entity?
Create a table containing the owner's key and the weak entity's partial key. Usually, their combination is the primary key.

### 27. How do you enforce 1:1 using a foreign key?
Place a foreign key on one side and add a UNIQUE constraint. Add NOT NULL if participation is mandatory on that side.
