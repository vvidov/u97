[📋 Table of Contents](../toc.md)

---

# logon timeout

Set the number of seconds to wait for a successful logon before yielding. 

USYS$Mnemonic_PARAMS = logon timeout : Seconds

USYS$Mnemonic_PARAMS = logtime: Seconds

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
Microsoft SQL Server connector |  MSS |  USYS$MSS_PARAMS  
PostgreSQL connector |  PGS |  USYS$PGS_PARAMS  
SAP HANA connector |  HAN |  USYS$HAN_PARAMS  
  
## Description

If this setting is not specified, the logon time expires after 32 seconds.