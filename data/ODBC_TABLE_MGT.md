[📋 Table of Contents](../toc.md)

---

# Table Management on ODBC

Tables are created on the fly, or via the Create Table utility. When you first attempt to access a table, Uniface needs to know if it exists. If the table does not exist, Uniface creates and indexes it, using the information from the application model. Taking into account the value of the [key syntax](key_syntax.md "Specify the syntax of indexes and primary keys.") connector option, the table is created as follows: 

  * The create table statement is issued. The primary key constraint is created within table creation. 

  * Indexes are created with the create index statement. 

## Overflow Tables

Overflow tables can be created on the fly. Entities that contain one of the following Uniface packing codes require both a standard table and an overflow table, if the data source does not support SQL_LONGVARCHAR or SQL_LONGVARBINARY: 

  * C* 

  * VC* 

  * U* 

  * VU* 

  * S* 

  * VS* 

  * R* 

  * VR* 

An overflow table contains the primary key from the base table, and the overflow information from the field which causes the overflow table. The name for an overflow table consists of the same name as the entity name with the prefix o (lower case) or O (upper case), depending on the connector option [identifier case](identifier_case.md "Case to use for table and column names.") (or id case). 

![Note icon](../images/note_icon.gif)Note:  The overflow mechanism is a technical encoding for larger amounts of data, and is not transparent to other applications. 

**Related Information**  

Overflow Tables