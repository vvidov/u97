[📋 Table of Contents](../toc.md)

---

# ri

Specify whether Uniface or the DBMS is responsible for maintaining referential integrity.

USYS$Mnemonic_PARAMS = ri : uniface | dbms

## Values

  * unifaceUniface will provide referential integrity support. Default, if ri not specified.

  * dbmsthe DBMS will provide integrity support. In this case, referential integrity scripts must be generated containing the the table an constraint specifications that define the relationships. 

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector version U3.x |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
PostgreSQL |  PGS |  USYS$PGS_PARAMS  

**Related Information**  

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")