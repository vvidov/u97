[📋 Table of Contents](../toc.md)

---

# Key Management on ODBC

See the DBMS documentation for rules for primary and candidate keys. 

Uniface uses unique indexes for primary and candidate keys. Uniface uses duplicate indexes for all other keys 

The key is created when the table is created, either on the fly or via the Create Table utility. The SQL statement is issued from within the create table statement. 

Key names are constructed using the table name.