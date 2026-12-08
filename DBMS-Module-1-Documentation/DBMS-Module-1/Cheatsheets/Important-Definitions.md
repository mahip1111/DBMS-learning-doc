# Important Definitions — DBMS Module 1

[← Module Home](../README.md)

1. **Data model:** A collection of concepts used to describe database structure, relationships and constraints.
2. **Data modeling:** The process of identifying and describing the data, relationships and rules needed by a system.
3. **Field:** A single item of data or property in a record.
4. **Record:** A collection of related fields describing one entity instance.
5. **File:** A collection of related records.
6. **Database:** An organized collection of logically related data.
7. **DBMS:** Software that enables users and applications to define, create, retrieve, update and manage databases.
8. **Data redundancy:** Unnecessary duplication of data.
9. **Data inconsistency:** A situation in which different copies or representations of data disagree.
10. **External schema:** A user- or application-specific view of the database.
11. **Conceptual schema:** The overall logical structure of the database.
12. **Internal schema:** The physical storage representation of the database.
13. **Data independence:** The ability to change a schema at one level without requiring changes at the next higher level.
14. **Physical data independence:** Ability to change internal storage details without changing the conceptual schema.
15. **Logical data independence:** Ability to change the conceptual schema without unnecessarily changing external views.
16. **Entity:** A distinguishable real-world object or concept about which data is stored.
17. **Entity set:** A collection of entities of the same entity type.
18. **Attribute:** A property that describes an entity.
19. **Relationship:** A meaningful association among entities.
20. **Key:** An attribute or set of attributes used to identify an entity instance or relation row.
21. **Super key:** Any attribute set that uniquely identifies a row.
22. **Candidate key:** A minimal super key.
23. **Primary key:** The candidate key selected as the main identifier.
24. **Foreign key:** An attribute set that references a key in another relation.
25. **Composite attribute:** An attribute that can be divided into meaningful components.
26. **Multivalued attribute:** An attribute that can have multiple values for one entity instance.
27. **Derived attribute:** An attribute calculated from other stored data.
28. **Constraint:** A rule that database data must satisfy.
29. **Cardinality:** The maximum number of relationship instances in which an entity instance may participate.
30. **Total participation:** Every entity instance must participate in the relationship.
31. **Partial participation:** Participation is optional for some entity instances.
32. **Strong entity:** An entity type with its own key for independent identification.
33. **Weak entity:** An entity type that depends on an owner entity's key together with a partial key for identification.
34. **Partial key:** An attribute that distinguishes weak-entity instances belonging to the same owner.
35. **Junction table:** A table used to represent a many-to-many relationship.
