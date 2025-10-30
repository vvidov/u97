[📋 Table of Contents](../toc.md)

---

# Global Transactions and TM-Controlled Database Connectors

Transactions can be controlled by Uniface via a DBMS connector, in which case they are local transactions, or by a 3rd party transaction manager , in which case they are global transactions. When a transaction manager is used, the Uniface database connector is referred to as being TM-controlled. 

A local transaction involves only one process on a single computer and it accesses only one DBMS. It is confined to the boundaries of the process, and one local transaction is needed for each DBMS. 

A global transaction can involve multiple DBMSs, multiple server processes and multiple computers. For this reason, global transactions are also called distributed transactions.

To keep track of global transactions, the following types of information are required: 

  * Location of services in server processes 

  * Mapping of service requests to server processes 

  * The client process from which a service request originated 

Depending upon the database connector, you need to take the following factors into account: 

  * LockingCheck if the behavior differs between local and global transactions. 

  * Isolation levelThis may differ between local and global transactions. 

  * MultiplexingMultiple DBMS connector connections may be multiplexed into one DBMS connection. The DBMS connector is not be aware of this situation unless it can query the DBMS for a connection identifier. Connectors which perform internal administration based on path ID could have problems. 

**Subtopics**

  * TM-Controlled DBMS Connectors  
A database connector can be controlled by a transaction manager only if it is TM-capable. 
  * [Communication Between the Uniface and TM Middleware](Communication_between_the_UNIFACE_and_TM_middleware.md)  
The interaction and communication between Uniface, TM middleware, and the DBMS is via specific interfaces and connectors. 
  * Transaction Manager Control