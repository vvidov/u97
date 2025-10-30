[📋 Table of Contents](../toc.md)

---

# connections

Set the number of concurrent connections the connector is allowed to maintain. 

USYS$Mnemonic_PARAMS = connections: Number

USYS$Mnemonic_PARAMS = oc: Number

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
PostgreSQL |  PGS |  USYS$PGS_PARAMS  
SAP HANA connector |  HAN |  USYS$HAN_PARAM  
  
## Description

If this setting is not specified, the connector defaults to 16 concurrent connections. Multiple parallel connections can be created by using entity-to-path mappings. For example: 

     $MSS1 = mss:ROSE.repository||
    $MSS2 = mss:ROSE.repository||
    *.DICT $MSS1:*.*
    *.PRATT $MSS2:*.*