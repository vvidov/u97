[📋 Table of Contents](../toc.md)

---

# Table Management on Rdb

## Table Creation

Tables are created either on the fly or by using the Create Table utility. It is recommend that you use the Create Table utility and the Rdb SQL utility to execute the generated script. Tables created on the fly are committed by the RDB connector as soon as they are created. 

## Table Names

Table names can be up to 31 characters long and contain letters, numbers, dollar signs ($) and underscores (_). The first character of a table name must be a letter. The last character of the table name must not be a dollar sign or an underscore. If a table name exceeds 31 characters, the name is truncated to 31 characters. If the table name ends with a dollar or underscore, the name is truncated at the last character preceding the dollar sign or underscore. 

## Overflow Tables

Primary key fields are reproduced in a table that has the same name as the base table, but with the prefix O. The maximum length of the table name is 31 characters. If the table name exceeds 31 characters when the prefix O is added, the name is truncated to 31 characters. 

## Definition Dependency

The definitions of Rdb tables and indexes are taken from the definitions of entities in the Uniface application model. If you change the application model entity definitions after the Rdb tables and indexes are created, or after the generation of the SQL script to create those tables and indexes, then you may have to re-create or alter those tables and indexes. For this reason, you must keep track of the dependencies between the Uniface application model and the database objects in Rdb.