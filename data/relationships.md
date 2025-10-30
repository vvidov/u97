[📋 Table of Contents](../toc.md)

---

# Relationships

Relationships define associations between one entity and another. Relationship development objects specify the primary or candidate keys to be used in maintaining the association, as well as the delete constraints to be used when deleting occurrences in the related entities.

Uniface supports one-to-many relationships and uses these as the basis for modeling one-to-one and many-to-many relationships. 

One-to-one relationships can be defined by a one-to-many relationship in which the foreign key in the many entity is a candidate key (a field or combination of fields that is unique).

Many-to-many relationships must be implemented by creating an intermediate entity. For example, an employee can be assigned to multiple projects and a project can involve many employees. In the following illustration, the Employment entity handles the many-to-many relationship between an employee and projects. 

Figure 1. Modeling Many-to-Many Associations  
![Modeling Many-to-Many Associations](../images/datamodel.jpg)

**Subtopics**

  * [Defining Relationships](Define_a_relationship.md)  
Before defining a relationship, ensure that you have defined the fields and keys that will be used in the relationship.
  * [Intermodel Relationships](Intermodel_relationships.md)  
Intermodel relationships can exist between entities in different application models. They behave as though they are owned by the many entity. This means that when you carry out an operation on the many entity, this also directly affects the intermodel relationship.

**Related Information**  

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")