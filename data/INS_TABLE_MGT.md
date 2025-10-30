[📋 Table of Contents](../toc.md)

---

# Table Management on Ingres

## Table Creation

Table creation happens on the fly, meaning that if a table does not exist at run time, Uniface creates it, and builds indexes using the information in the application model. Alternatively, you can use the Create Table utility.

When you insert a row immediately after Uniface has created a table on the fly, an Ingres (INS) error can occur, causing the insertion to fail. If this happens, Ingres issues the error message 4709 (Query plan rendered useless...). The connector attempts to insert the row a second time, because this usually solves the problem. If the insertion fails again, the connector performs a rollback. The solution here is to try inserting again later or to use the Create Table utility. 

## Overflow Tables

Segmented fileds are fully supported. The name for an overflow table is the same as the entity name with the prefix O.