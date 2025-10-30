[📋 Table of Contents](../toc.md)

---

# Referential Integrity Management for Sybase

The SYB connector provides referential integrity support by means of the Create Script utility. Relationships between foreign keys and primary keys or candidate keys are supported.

By default, Uniface referential integrity is enabled. To use Sybase referential integrity you must set the dbms ri connector option in your assignment file. 

![Note icon](../images/note_icon.gif)Note:  Sybase does not allow the creation of DBMS referential integrity controls on views. These controls must be created on the base table or tables. 

The following types of referential integrity can be created using the SYB connector: 

Table 1. SYB referential integrity types Action  |  Type of referential integrity   
---|---  
Insert  |  Restrictive (RES).   
Update  |  Restrictive (RES).   
Delete  |  Restrictive (RES), cascading (CAS) and nullify (NUL).   
  
## Referential Integrity Controls

Referential integrity can be maintained by the Sybase DBMS using a combination of primary key constraints, foreign key constraints, and triggers. 

Each individual relationship is controlled either by a foreign key constraint or by a group of triggers. Restrictive relationships are controlled by foreign keys and nonrestrictive ones are controlled by a group of triggers. 

An individual table may be in both restrictive and nonrestrictive relationships. In this situation, the table is controlled by both foreign key constraints and triggers, but each individual relation is controlled by either a foreign key constraint or by a trigger. 

## Primary and Foreign Key Constraints

The SYB connector creates a primary key constraint for all tables it creates so that the DBMS can understand the primary key definition. 

Sybase foreign key constraints can be used to maintain the referential integrity of restricted relationships. Therefore, when the Create Script utility is used to create SQL scripts to enforce referential integrity constraints in the DBMS, the SYB connector creates a foreign key constraint for each foreign key which has a restricted delete. 

A foreign key constraint controls the following: 

  * Restrictive insert on the many table. 

  * Restrictive update on both the one and many tables. 

  * Restrictive delete on the one table. 

The foreign key constraint can be added to, or dropped from, the table using the Sybase SQL statement alter table. 

The name of the constraint is the name given on the Create Script utility. If the name is longer than 30 characters, only the first 30 characters are used. 

Relationships with cascading or nullify deletes cannot be controlled via a foreign key constraint. Therefore, Sybase insert, update, and delete triggers must be created for these types of relationships. 

## Triggers

Triggers are created for nonrestrictive relationships, that is, containing either a cascading (CAS) or nullify (NUL) delete. 

In a nonrestrictive relationship, all inserts, updates, and deletes must be controlled via triggers. That is, for each relationship, triggers are used to control the entire relationship. 

The following describes which triggers are created: 

  * Insert: One insert trigger is created for each many table which participates in at least one relationship which has either a cascading or nullify delete. The insert trigger controls the restrictive inserts for all relationships which have a cascading or nullify delete. 

  * Update: One update trigger is created for each table which participates in at least one relationship which has either a cascading or nullify delete. The update trigger controls the restrictive updates for all relationships which have a cascading or nullify delete. 

  * Delete: One delete trigger is created for each one table which participates in a relationship which has either a cascading or nullify delete. The trigger controls all cascading and nullify deletes. Restrictive deletes are not controlled via the trigger since restrictive relationships are controlled via foreign key constraints. 

Trigger names are created by adding a suffix to the table name. If a table name is longer than 21 characters, only the first 21 characters are used to generate the trigger name. The 21st position truncation point is used on all platforms. For example, the trigger names for a table called cust are as follows: 

    cust_TR_INS /* Insert trigger */
    cust_TR_UPD /* Update trigger */
    cust_TR_DEL /* Delete trigger */

## Referential Integrity Violations

When a restrictive relationship is violated, the transaction which caused the violation is rolled back, but the transaction state of the logon path is not modified. 

Therefore, users who want the transaction to be rolled back when referential integrity is violated must issue a rollback on the Uniface Store trigger when the store fails. For example: 

    ;trigger Store
    store
    if ($status < 0)
    rollback

When a trigger detects a violation of a restrictive referential integrity control, a Sybase rollback trigger command is issued. This command rolls back the work performed by the trigger and by the command which caused the Sybase trigger to fire. 

## Data Conversion and Referential Integrity

The procedure for data conversion into tables which participate in a relationship is different than data conversion into tables which are not in a relationship. 

To insert data into a table which participates in a relationship, either the data must be loaded in an order which preserves referential integrity at all times or the procedure described in the remainder of this section must be used. 

**Subtopics**

  * [Locking Support on Sybase](SYB_LOCKING_CONSID.md)  
Uniface provides optimistic and paranoid locking. Optimistic locking is used except when the read/lock instruction is issued. All locking is performed by the Sybase DBMS. 
  * [Transaction Control on Sybase](SYB_COMMIT_ROLLBACK_CONSID.md)  
Both commit and rollback instruction are fully supported by Sybase.