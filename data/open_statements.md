[📋 Table of Contents](../toc.md)

---

# open statements

Specify the number of statements held open by the connector.

USYS$Mnemonic_PARAMS = open statements : Number

USYS$Mnemonic_PARAMS = os : Number

## Arguments

Numberthe number of statements to be held open. If not specified, the default number of statements maintained is 128.

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
ODBC connector |  ODx |  USYS$ODx_PARAMS  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
PostgreSQL connector |  PGS |  USYS$PGS_PARAMS  
SAP HANA connector |  HAN |  USYS$HAN_PARAMS  
Solid connector |  SOL |  USYS$SOL_PARAMS  
  
## Description

This option specifies the number of statements that the connector maintains in administration before closing the last recently used one.