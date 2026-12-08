# 07. Classification of Data Models

[← Module Home](../README.md)

## 1. Why are there different data models?

Different applications need different ways to describe data. A small application may need a simple table structure. Another system may need to describe complex objects or a graph of connected information.

A data model gives us a way to represent database structure. Different models emphasize different ways of organizing and connecting data.

## 2. Three broad levels often discussed

### A. Conceptual data model

This describes data from a high-level business or user perspective.

It focuses on:
- what entities exist;
- what properties matter;
- how entities are related.

It avoids low-level implementation details.

**Example:** Student enrolls in Course.

### B. Logical data model

This gives a more detailed logical structure. It may specify attributes, keys, relationships and constraints, while still not depending on a particular physical storage implementation.

**Example:** Student(roll_no, name, email), Course(course_id, title), Enrollment(roll_no, course_id).

### C. Physical data model

This describes how the database is implemented in a particular DBMS or storage environment, including physical storage choices and access structures.

**Example:** indexes, file organization, storage pages and implementation-specific details.

```mermaid
flowchart TD
    A[Conceptual Model<br/>Business view] --> B[Logical Model<br/>Detailed logical structure]
    B --> C[Physical Model<br/>Implementation and storage]
```

## 3. Common database model families

### A. Hierarchical model

Data is organized in a tree-like structure with parent-child relationships.

```text
             College
                |
       -------------------
       |                 |
    Student           Teacher
       |
    Address
```

A child record is typically connected through a parent structure. This model is suitable for naturally hierarchical data, but many-to-many relationships can be awkward.

### B. Network model

The network model allows records to have more flexible links, including multiple parent-like connections. It can represent more complex relationships than a strict tree.

Think of a graph in which a node can connect to multiple other nodes.

### C. Relational model

Data is represented using relations, commonly implemented as tables.

| roll_no | name |
|---:|---|
| 101 | Asha |
| 102 | Rahul |

Rows represent tuples/records; columns represent attributes. Relationships are commonly represented using keys.

### D. Object-oriented model

Data is represented using objects, combining data with object-oriented concepts such as identity and behavior.

### E. Object-relational model

This combines relational database ideas with selected object-oriented features.

## 4. Quick comparison

| Model | Main idea | Visual mental picture |
|---|---|---|
| Hierarchical | Parent-child tree | Tree |
| Network | Flexible record links | Graph |
| Relational | Tables and relationships through keys | Tables |
| Object-oriented | Objects | Objects/classes |
| Object-relational | Relational + object features | Tables with richer types |

## 5. Do not confuse the two classifications

The terms **conceptual, logical and physical** describe levels of modeling detail.

The terms **hierarchical, network, relational, object-oriented** describe families or approaches for representing data.

They answer different questions.

## 6. Interview answer

> Data models can be discussed by level—conceptual, logical and physical—or by database model family, such as hierarchical, network, relational, object-oriented and object-relational. Conceptual models capture business meaning, logical models describe detailed structure, and physical models describe implementation and storage.

## 7. Quick revision

- Conceptual = what the business needs.
- Logical = detailed logical structure.
- Physical = implementation/storage details.
- Hierarchical = tree.
- Network = flexible links.
- Relational = tables.
- Object-oriented = objects.

## 8. Practice

1. Which model family naturally looks like a tree?
2. Which model represents data in tables?
3. What is the difference between logical and physical modeling?
4. Why can a network model represent more flexible links than a strict hierarchy?
5. Are “relational” and “conceptual” categories answering the same question?

[Next: ER Model Basics →](../08-ER-Model-Basics/README.md)
