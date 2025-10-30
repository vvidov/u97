[📋 Table of Contents](../toc.md)

---

# Uniface I/O Behavior

Uniface allows you to access data in multiple DBMSs in a uniform way, simultaneously. The term DBMS is used generically here to describe any structured form of data storage that Uniface understands. According to this definition, a record management system such as RMS is also a DBMS. All the actions carried out on database tables or files occur via the DBMS interface. 

Figure 1. DBMS Interface  
![DBMS Interface connects with DBMS connectors](../images/ioInterfaces.png)

The DBMS interface comprises a standard set of calls that handle every action you want to carry out. For example, the DBMS interface generates a select call when a user tries to retrieve data from the database and a write call for inserting data into the database. 

## DML and DDL

The DBMS interface accesses a DBMS via a DBMS connector, which translates the Uniface calls into the Data Definition Language (DDL) or Data Manipulation Language (DML) of whichever DBMS you are using. 

For example, a user can retrieve data from a database by clicking a button that invokes the ^RETRIEVE structure editor function. This initiates the following sequence of events:

  1. The ^RETRIEVE function activates the <Retrieve> trigger for the component.

  2. The retrieve Proc statement in the <Retrieve> trigger activates the Read trigger for every entity in the component.

  3. The read Proc statement in the Read trigger of each entity causes the DBMS interface to issue the S (Select) call to the DBMS connector in the path, for each retrieved occurrence of each entity.

  4. The DBMS connector selects the required data from the database using the correct DML.

Provided you do not use DBMS-specific functionality such as SQL code (with the sql Proc statement), you can port your Uniface application to drive many different DBMSs without recoding. The calls from Uniface always remain the same, although the implementation can differ between DBMSs. 

**Subtopics**

  * [Database Access](dbmsAccess.md)  
Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database (or databases) can be provided in an assignment file, a command line instruction, or in open Proc instruction.
  * [Data Retrieval](DBMS_driver_logic_when_retrieving.md)  
Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist. 
  * [Transaction Control](Transaction_control.md)  
A transaction is a complete, logical unit of work. It usually involves adding, deleting or updating one or more logically related records in one or more databases. With Uniface, you can explicitly define a transaction with the commit Proc instruction. If an error occurs, a transaction can be rolled back with the rollback Proc instruction.
  * [Locking Strategies](Locking_strategies.md)  
Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.