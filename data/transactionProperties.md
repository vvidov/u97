[📋 Table of Contents](../toc.md)

---

# Transaction Properties

List of transaction properties for the signature; items are delimited with GOLD ;

Enter a GOLD ; delimited list using the following format:

TYPE=TypeNumber;COMMIT=T|F

Table 1. TypeNumber values Value  |  Transaction type   
---|---  
1  |  Transaction support.   
2  |  No transaction support.   
3  |  Requires running transaction.   
4  |  Requires transaction.   
5  |  Requires new transaction.   
  
The COMMIT value specifies whether automatic commit is enabled for the signatures you are updating. It corresponds to the Transaction Auto Commit property.