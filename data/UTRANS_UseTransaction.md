[📋 Table of Contents](../toc.md)

---

# Use Transactions

For TUXEDO implementations only, enables the use of transactions for the component described by this signature. _Note: Tuxedo is no longer supported._

## Description

When selected, you can set the transaction mode for the component in a distributed transaction processing environment. The transaction mode you select applies to all operations located in the service. 

Table 1. Transaction Modes  Transaction Mode |  Desription   
---|---  
Transaction Support |  A global transaction context is not mandatory for the component.   
No Transaction Support |  The component cannot run without a transaction context.   
Requires Running Transaction |  The component can only be used when there is a running transaction. If no transaction is available, the client starts a new transaction.   
Requires Transaction |  The component requires a transaction. This means that if a transaction is not present, the component starts and commits its own transaction.   
Requires new Transaction |  The component requires a new transaction. This means that the component cannot share the transaction context in which its instance was created. The component must then start and commit its own transaction.   
  
In a distributed transaction environment, the client can start a transaction, and one or more services started by the client can participate in the transaction. When an operation that is located on a server is called, the server switches the DBMS to this transaction, so the service works on a transaction that is already started.