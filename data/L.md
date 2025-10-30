[📋 Table of Contents](../toc.md)

---

# L

Set maximum number of locks. 

USYS$INS_PARAMS LN

## Arguments

Nmaximum number of page locks required for a table, before locking escalates to a table lock. The number specified must be greater than or equal to 0. If you specify 0, the system maximum is chosen. 

## Use

Cannot be used with the U4.0 INS connector and a TM-enabled path. 

## Description

For information on page locks, refer to your Ingres documentation.