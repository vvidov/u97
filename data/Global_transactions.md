[📋 Table of Contents](../toc.md)

---

# Global Transactions

A global transaction is also known as a distributed transaction. It describes the work done by a resource manager anywhere in a network for a single unit of work. A global transaction can involve several services located in different server programs, and on different computers. An application program defines the start and end of a global transaction, and a single TP monitor manages the initiation and completion of the global transaction. 

![Note icon](../images/note_icon.gif)Note:  Parallel transactions are not allowed in combination with global transactions. 

To work in a client/server environment, the user interface (forms), and the business logic (services) are separated from each other. Services have direct DBMS access to certain database entities containing the business information. These services can also run on the same computers as where the data is stored. For most transactions, Uniface client/server environment does not allow several multiple services to take part in the same transaction. However, in a distributed transaction environment, the client starts the transaction and multiple services then works within the same transaction. To start a transaction on the server, the component is marked as transactional in the Signature Editor. 

See the table for transaction mode values that are specified in the Signature Editor: 

Table 1. Transaction mode values Transaction mode  |  Caller in Global TX  |  Transactional Transport  |  Additional actions   
---|---|---|---  
1 Supports a transaction  |  Yes  No  |  Yes  No  |  \-  \-   
2 No support for a transaction  |  Yes  No  |  No  No  |  \-  \-   
3 Requires a running transaction  |  Yes  No  |  Yes  Yes  |  \-  Start transaction in the client   
4 Requires a transaction  |  Yes  No  |  Yes  No  |  \-  Start transaction in the server   
5 Requires a new transaction  |  Yes  No  |  No  No  |  Start the transaction in the server  Start the transaction in the server   
  
The transaction mode is set for all operations located in the service. Mode 3 in is recommended because the first activate from the client to an operation located on the server starts the transaction. Further activate statements to other operations use the same transaction. Transactions are also shared between services located on other systems using another transactional TX/XA DBMS. The client has full control over the transaction. The client commits if all operations succeed. A rollback is performed if one of the operations fails, or if the user quits the whole transaction. The operation in the service does not end the transaction (commit or rollback), because it is not the owner of the transaction. The client started the transaction, therefore, only the client can end it. 

If a server calls an operation located on a server, the server changes the DBMS to this transaction and the service shares the transaction. 

![Note icon](../images/note_icon.gif)Note:  The term client refers to the owner of the transaction. The client can be a service on a server. 

## Transaction management interface

The transaction manager uses the distributed transaction demarcation (TX) X/Open foundation standard used for all communication between a transaction manager, the server, and the DBMS. 

## DBMS interface

The modified DBMS interface allows the transaction manager to take control of distributed transactions. All open, commit, and rollback TX statements are executed via the transaction manager interface. All SQL statements are generated and executed through the DBMS interface. 

For example, when the application communicates with the database, the database is opened and the transaction manager connector informs the transaction manager that the database is open. 

## Just-in-time start of global transactions

This section describes how transactions start when using a transaction manager to control transactions. Transactions on TP monitors are started by the transaction manager, Just-In-Time. The transaction is started when an operation is activated, or when entities are accessed by components. The transaction manager starts transactions for components or entities that are under the control of the transaction manager. The components and entities must be located on a path in the [TM] section of the assignment file. 

When initializing the transaction manager, the Uniface DBMS drivers are checked to see if they use transaction managers. Only middleware servers can use the database. Servers can be changed between transactions. 

The Uniface transaction manager opens the TP monitor on the server at start-up. The Uniface transaction manager opens the TP monitor on the client for the first component under transaction manager control. Transactions are not started for the INIT, for example newinstance and cleanup deleteinstance operations. 

## Owner of the transaction and deleting the owner

The component instance that starts the transaction becomes the owner of the transaction. A rollback or commit of the global transaction is performed when this owner instance is deleted. This is the same as using the Proc statement rollback or commit. The default behavior is rollback. 

## Commit and rollback functionality

The behavior of the Proc statements commit and rollback changes when using a transaction manager. The Proc statements commit and rollback are performed when the global transaction is running. The owner and other component instances within the same process end the transaction. A commit or rollback works when the path is listed in the [TM] section of the assignment (.asn) file. 

## Parallel transactions

Parallel transactions are not allowed on paths which are TM-enabled. Parallel transactions are not allowed in combination with global transactions. 

In a 4GL, it is possible to start parallel connections to the DBMS through the newinstance command if transactions is set to true. However, this is not possible on entities that are under the control of a transaction manager. The transaction manager has control and only one global transaction is possible for each Uniface process.