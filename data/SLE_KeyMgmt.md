[📋 Table of Contents](../toc.md)

---

# Key Management on SQLite

Table 1. Primary and Candidate KeysTypes of Key Created: |  Uniface uses the primary key specification to create a primary key with not null specified for the key fields.  Candidate keys are identical to unique indexes.   
---|---  
Key Creation: |  The key is created when the table is created, either on the fly or via the Create Table utility. The SQL statement is issued from within the create table statement.   
Key Names: |  Key names are constructed using the table name.