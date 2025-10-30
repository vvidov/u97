[📋 Table of Contents](../toc.md)

---

# Create Table Restrictions

The following restrictions apply when using the Create Table form:

  * Nested subtypes are ignored after the first level of nesting.

  * Nonexistent foreign key fields are not detected. You should check the inclusion of all primary keys in a many entity to ensure that it exists in the related one entity.

  * Incompatible data types in foreign keys are not detected.

  * If you define more than one nullify relationship with overlapping foreign key fields between two entities, this results in a semantically incorrect Delete trigger within the DBMS.

  * Because the priority of the delete action ensures that only the most efficient triggers are created, defining multiple relationships can result in the creation of a different trigger than the one you intended.

  * Entity assignments can cause inconsistent naming in some statements. Changing the entity name using an assignment file does not affect the names used in drop trigger and create trigger statements, although it affects the names of tables, indexes, and stored procedures.

For example, the following assignments cause the Create Table utility to use the assigned names (ENT2 and ENT4) for tables and stored procedures in:

    Rdbentcs1 $RDB:ent2
    entcs1 $RDB:ent4