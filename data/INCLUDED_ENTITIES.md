[📋 Table of Contents](../toc.md)

---

# Included Entities

An included entity is an entity that is defined as a field in another entity. It cannot have keys or relationships.

![Caution icon](../images/caution_icon.jpg)Caution:

It is recommended that you avoid using included entities unless you need to use an existing database in which included entities were defined.

When defining included entities, consider the following:

  * Fields in an included entity cannot be indexed because included entities are in the variable-length part of the record.

  * It is not possible to retrieve individual occurrences of the included entity separately from the parent entity because an included entity is a physical part of its parent entity.

  * There is no separate I/O performed for included entities, and included entities cannot have any key definitions. All entity-level I/O Procs for included entities are ignored.

  * An included entity may itself contain an included entity, but you cannot define subtypes for an included entity.

**Subtopics**

  * [Define an Included Entity](Define_an_included_entity.md)  
Avoid defining included entities unless you need to use an existing database in which included entities were defined.