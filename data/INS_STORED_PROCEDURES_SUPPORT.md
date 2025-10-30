[📋 Table of Contents](../toc.md)

---

# Ingres Stored Procedures

The table names and suffixes used for stored procedures are shown in the table: 

Table 1. Stored Procedure Names and Actions Procedures  |  I/O Operations  
---|---  
TableName_D |  Deletes a row using primary key information.   
TableName_DU |  Deletes a row using primary key information. If the table contains a U_VERSION field, that field is also included with the search conditions.   
TableName_L |  Locks a row which matches a specific primary key.   
TableName_P |  Tests return zero.   
TableName_U |  Updates a row using primary key information.   
TableName_UU |  Updates a row using primary key information. If the table contains a U_VERSION field, that field is also included with the search conditions.   
TableName_W |  Inserts a new row.   
  
The maximum length for stored procedure names is 32 characters. If the table name is longer than 32, only the first 32 characters are used to create the procedure name. If U_VERSION is present, only the first 31 characters are used. 

The INS connector optionally creates and uses stored procedures for delete, update, insert, and lock actions. Stored procedures are parsed at creation time, and compiled the first time they are executed. Procedures are executed with the execute procedure  SQL statement.