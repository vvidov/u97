[📋 Table of Contents](../toc.md)

---

# Ensuring Referential Integrity

You can ensure the referential integrity of data in Uniface applications by defining constraints in object properties, Proc code, and database scripts.

Uniface provides the following mechanisms for ensuring referential integrotiy:

Table 1. Ensuring referential integrity Constraints  |  How to implement   
---|---  
Declarative constraints  |  In your application model, create declarative definitions for relationships and foreign key rules. If both entities in a relationship are correctly handled in the component data structure, Uniface automatically enforces the constraints you have defined for that relationship.   
Database triggers via the Create Table utility  |  Use the Create Table utility to create database triggers that enforce delete constraints on the table in the database. This means that the constraints are enforced both when a Uniface application deletes a record and when a non-Uniface application deletes a record.   
Create Script utility  |  Some databases support the concept of declarative referential integrity constraints. Use the Create Script utility to define declarative constraints within the database. Declarative constraints are more efficient and are an integral part of the database structure.   
Customized constraints  |  Define these constraints using Proc code in Uniface triggers (for example, the Leave Modified Key trigger). This is a very specialized way of enforcing constraints in specific circumstances.   
  
For more information about whether your driver supports database referential integrity, consult the appropriate DBMS connector documentation.

**Related Information**  

Referential Integrity

[Implementing Referential Integrity in the Database](CREATING_RELATIONSHIP_IN_DATABASE.md "You can implement referential integrity in the database used by your application or the Repository.")

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")