[📋 Table of Contents](../toc.md)

---

# Table Management on SQLite

Tables are created on the fly, or by using the Create Table utility.

When you first attempt to access a table, Uniface needs to know if it exists. If the table does not exist, Uniface creates and indexes it, using the information from the application model. The table is created in the following way:

  1. The create table statement is issued. The primary key constraint is created within table creation.

  2. Indexes are created with the create index statement.

## Overflow Tables

For entities with only fixed length fields the maximum record size is 2GB-1. The maximum record size for entities that have variable-length fields is 8KB, the rest goes into the overflow table. 

Overflow tables are created on the fly when needed. An overflow table contains the primary key from the base table, and the overflow information from the field that causes the overflow table. The name for an overflow table consists of the same name as the lowercase entity name with the prefix O.

![Note icon](../images/note_icon.gif)Note:  The overflow mechanism is a technical encoding for larger amounts of data, and is not transparent to other applications. For more information, see [Overflow Tables](Overflow_tables_using.md "In some circumstances, Uniface splits occurrences of entities, physically storing the entity occurrence in a base table and an overflow table. For every record at the model level, Uniface creates one record in the base table and as many records as needed in the overflow table.").

## Segmented Field Support

Segmented fields, BLOBs, and CLOBs are supported.

##  Limits 

For details about the SQLite limits for records, indexes, tables, and fields, consult the SQLite documentation.