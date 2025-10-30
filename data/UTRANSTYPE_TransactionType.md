[📋 Table of Contents](../toc.md)

---

# Transaction Type

Transaction mode for the component in a distributed transaction processing environment

Attribute | Value  
---|---  
Physical Property Name| UTRANSTYPE  
Property Type| choice  
Value | Representation | Description  
---|---|---  
0| None|   
1| Transaction Support|   
2| No Transaction Support|   
3| Requires Running Transaction|   
4| Requires Transaction|   
5| Requires New Transaction|   
  
## Description

This property sets the transaction mode for the component in a distributed transaction processing environment. The transaction mode you select applies to all operations located in the component. 

In a distributed transaction environment, the client can start a transaction, and one or more services started by the client can participate in the transaction. When an operation that is located on a server is called, the server changes the DBMS to this transaction, so the service works on a transaction that has already been started.