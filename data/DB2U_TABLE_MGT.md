[📋 Table of Contents](../toc.md)

---

# Table Management for DB2

Tables are created on the fly, or using the Create Table utility. 

When you first attempt to access a table, Uniface needs to know if it exists. If the table does not exist, Uniface creates and indexes it, using the information from the application model. 

The table is created in the following way: 

  1. The create table statement is issued. The primary key constraint is created within table creation. 

  2. Indexes are created with the create index statement. 

## Segmented Fields

Segmented fields are supported. For more information, see segmented fields.

## Overflow Tables

Overflow tables can be created on the fly. Entities that contain one of the following Uniface packing codes require both a standard table and an overflow table: 

  * C* 

  * VC* 

  * U* 

  * VU* 

  * R* 

  * VR* 

An overflow table contains the primary key from the base table, and the overflow information from the field that causes the overflow table. The name for an overflow table consists of the same name as the entity name with the prefix O. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use table names of 30 characters if overflow tables are expected, because Uniface needs to prefix table names with O. 

![Note icon](../images/note_icon.gif)Note:  The overflow mechanism is a technical encoding for larger amounts of data, and is not transparent to other applications. 

**Subtopics**

  * [Key Management for DB2](DB2U_PRI_KEY_MGT.md)  

  * [Naming Rules for DB2](DB2U_NAMING_RULES.md)