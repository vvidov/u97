[📋 Table of Contents](../toc.md)

---

# Referential Integrity Management on Ingres 

Uniface handles referential integrity by default. 

Ingres is also capable of enforcing referential integrity. The connector can generate SQL scripts that create referential constraints for named relationships that are defined for use with referential integrity in your application model. All Uniface relationship types (restricted, cascade, and nullify) can be handled by Ingres. 

Enforcing referential integrity constraints in the DBMS has the following advantages:

  * Referential integrity constraints defined in the DBMS will enforce referential integrity even when a relationship entity marker is not painted on a Uniface form. 

  * Referential integrity constraints are enforced when modifying data outside Uniface. 

To allow Ingres to handle referential integrity

  1. Use the Create Table utility to create user tables that have been defined in your application model, but do not exist in the database. 

![Note icon](../images/note_icon.gif)Note:  Ingres cannot create constraints for tables that do not exist in your database. 

  2. Use the Create Script utility to generate an SQL script that can create all the necessary referential integrity constraints, rules, and procedures.

When using the Create Table utility, you must provide the database name on the Open Database form. If Ingres is not available on the Open Database form in your version of Uniface, select INGRES/SQL. 

  3. Use the Create Script utility to ensure that your database does not contain data that violates the referential integrity constraints that you are implementing. 

  4. Execute the SQL scripts that you created with the Create Table utility in the Ingres Terminal Monitor. 

![Note icon](../images/note_icon.gif)Note: You cannot execute the generated SQL using the Uniface SQL Editor.

  5. Set the I connector option to prevent Uniface from checking referential integrity.

(If you delete an entity that is the one entity in a one-to-many relationship, Uniface no longer issues any delete or nullify calls to your database for the many entity.) 

**Subtopics**

  * [Locking Support on Ingres](INS_LOCKING_CONSID.md)  

  * [Transaction Control on Ingres](INS_COMMIT_ROLLBACK_CONSID.md)