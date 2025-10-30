[📋 Table of Contents](../toc.md)

---

# logon timeout

Set the logon timeout. 

USYS$Mnemonic_PARAMS = logon timeout :  Seconds

USYS$Mnemonic_PARAMS = logtime: Seconds

## Use

Applies to |  Mnemonic |  Connector Syntax |  Default  
---|---|---|---  
Microsoft SQL Server connector |  MSS |  USYS$MSS_PARAMS |  32  
MySQL connector |  MQL |  USYS$MQL_PARAMS |  10  
ODBC connector |  ODn |  USYS$OD2_PARAMS |  32  
PostgreSQL connector |  PGS |  USYS$PGS_PARAMS |   
solidDB connector |  SOL |  USYS$SOL_PARAMS |  10  
  
## Description

If this option is not set, the logon time expires after ten seconds.