[📋 Table of Contents](../toc.md)

---

# hold statements

Specify whether statements remain open after a commit.

USYS$Mnemonic_PARAMS = hold statements : on | off

USYS$Mnemonic_PARAMS = hs : on | off

## Values

  * onthe current statement remains open, and the complete hit list remains available, so it is possible to fetch the next items in the hit list.

  * offwhen a commit is performed, the current hit list is truncated, and the statement used to retrieve it is discarded. Default if hold statements is not defined.

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS  
Microsoft SQL Server connector |  MSS |  USYS$MSS_PARAMS  
Microsoft Server Mobile/Compact connector |  MSM |  USYS$MSM_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
ODBC connector |  ODx |  USYS$ODx_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
PostgreSQL connector  |  PGS |  USYS$ORL_PARAMS  
solidDB connector |  SOL |  USYS$SOL_PARAMS