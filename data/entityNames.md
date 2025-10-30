[📋 Table of Contents](../toc.md)

---

# entity names

Specifies the case for table names.

USYS$Mnemonic_PARAMS = entity names :  upper | lower

USYS$Mnemonic_PARAMS = ents : upper | lower

## Use

Applies to |  Mnemonic |  Connector Syntax |  Default  
---|---|---|---  
Microsoft SQL Server |  MSS |  USYS$DB2_PARAMS |  lower  
MySQL |  MQL |  USYS$MQL_PARAMS |  upper  
ODBC connector |  ODx |  USYS$OD2_PARAM |  upper  
PostgreSQL |  PGS |  USYS$PGS_PARAMS |  lower  
SAP HANA |  HAN |  USYS$HAN_PARAMS |  lower  
  
## ODBC

For the ODBC connector, entity names also specifies the case for column names; it is identical to identifier case.

**Related Information**  

identifier case