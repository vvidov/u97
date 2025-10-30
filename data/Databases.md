[📋 Table of Contents](../toc.md)

---

# Types of Database

Uniface recognizes two kinds of database systemthose that manage individual fields within records (field-level DBMS) and those that manage records or files (record-level DBMS). 

## Relational Databases

Most, but not all, field-level DBMSs are relational. A relational database management system (RDBMS) stores and retrieves data according to the relational data model. Not every field-level DBMS is relational, but every RDBMS is a field-level database. 

A relational database management system (RDBMS), such as Oracle or Microsoft SQL Server, stores fields as columns within a table, and maintains information about the field length and storage format of each field. 

An RDBMS supports both a data definition language (DDL) and a data manipulation language (DML), which is usually SQL. The DDL allows database objects to be defined or described. The DML, which is sometimes called a _query language_ , allows database objects to be manipulated or processed. 

## Record-Level Databases

A record-level DBMS is a relatively simple type of DBMS that stores and retrieves data in the form of records. With the possible exception of fields within indexes, it does not support the concept of fields. Access techniques are based on the physical data structures. Records can be retrieved by their position in the file and by indexes. An example of a record-level DBMS is RMS. The majority of record-level database systems do not support a DDL or a DML. 

**Subtopics**

  * Primary and Candidate Keys  
In relational databases, each entity must have a primary keya field or collection of fields with a value that uniquely identifies an occurrence of an entity. 
  * Referential Integrity  
Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.
  * Overflow Tables  
In some circumstances, Uniface splits occurrences of entities, physically storing the entity occurrence in a base table and an overflow table. For every record at the model level, Uniface creates one record in the base table and as many records as needed in the overflow table.