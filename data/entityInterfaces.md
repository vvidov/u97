[📋 Table of Contents](../toc.md)

---

# Entity Interfaces

An entity interface defines the physical storage format of an entity in a database.

In most cases, you can rely on the default behavior of Uniface and the DBMS to handle the way entities are stored, including: 

  * Size of the entity in the database 

  * Length of each occurrence 

  * Character set used for storing the data 

  * Variable-length techniques for storing included entities 

You only need to consider defining your own entity interfaces if you want to change the defaults. You can define entity interfaces directly for individual entities or create an entity interface template that can be used by multiple entities.