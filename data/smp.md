[📋 Table of Contents](../toc.md)

---

# smp

Include the entire Unicode range (SMP) to enable storage of the entire Unicode range (or SMP) in W packing code fields..

USYS$Mnemonic_PARAMS = smp : on | off

## Description

By default, the connector allows storage only of UCS-2 (or BMP) Unicode characters for the W packing code. Specify the connector option smp:on to enable storage of the entire Unicode range (or SMP) in W packing code fields. 

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
PostgreSQL  |  PGS |  USYS$PGS_PARAMS  
solidDB |  SOL |  USYS$SOL_PARAMS