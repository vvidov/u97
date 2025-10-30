[📋 Table of Contents](../toc.md)

---

# Index Management on Microsoft SQL Server

The following types of index are created: 

  * UNIQUE CLUSTEREDprimary keys 

  * UNIQUE NON-CLUSTEREDcandidate keys 

  * NON-UNIQUE, NON-CLUSTEREDall others 

The index is created when the table is created, either on-the-fly or via the Create Table utility, which generates a create index SQl statement. 

The syntax for index names is TableNameIn, where n is the number of the index. If a table name is too long to allow this, within the 30 character limit, Uniface truncates it accordingly.