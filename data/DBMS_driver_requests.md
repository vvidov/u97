[📋 Table of Contents](../toc.md)

---

# Database Connector Requests

Database connector requests are recognized by every Uniface DBMS connector. Each request is identified by an alphabetic character, such as O for Open or S for Select. You need to know these requests and the modes that some of them use, when analyzing I/O messages in the message frame. 

Connector requests activate application-level processing. You can set parameters on the application level to send I/O messages about the operation of these requests to the message frame. 

**Subtopics**

  * * Wildcard delete/nullify  
Nullify or delete using a wildcard. 
  * [A Logoff](A_Logoff.md)  
Log off (terminate session). 
  * [C Commit](C_Commit.md)  
Commit transaction. 
  * D Delete  
Delete existing record or row. 
  * F Fetch  
Fetch one record or row. 
  * G Global transaction  
Enable transaction manager logon. 
  * I Info  
Information (connector characteristics). 
  * L Logon  
Log on to database (initiate session). 
  * M Message  
Convert error code to error text. 
  * N Name table  
Construct the name of the overflow table. 
  * O Open  
Open or create file or table. 
  * Q Sql  
Execute SQL statement. 
  * R Rollback  
Roll back transaction. 
  * S Select  
Select records or rows matching a profile. 
  * U Update  
Update existing record or row. 
  * W Write  
Write or insert one record or row. 
  * Z Close  
Close file or table.