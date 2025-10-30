[📋 Table of Contents](../toc.md)

---

# Index Management on Ingres 

Indexes are created on the fly or with the Create Table utility. The following types of index are created: 

  * For primary key fields, a primary key constraint is created, which causes an implicit index to be created by Ingres. 

  * For candidate key fields, a unique constraint is created, which causes an implicit index to be created by Ingres. 

  * For all fields that are not primary or candidate keys, an index is created by Uniface. 

Table 1. Index Name Creation Types of Field  |  Index Names Created   
---|---  
Primary key  | TableName_pk  
Candidate key  | TableName_ckn  
All other fields  | TableName_in  
  
n is the index number within the entity definition.