[📋 Table of Contents](../toc.md)

---

# R

Set readlock to shared. 

USYS$INS_PARAMS R

## Use

Cannot be used if the U4.0 connector is configured and a TM is running. Use Ingres environment variables (such as ING_SYSTEM_SET, ING_SET_DBNAME, and ING_SET) to specify locking parameters. See your Ingres documentation for information on these environment variables. 

## Description

By default, Uniface sets the Ingres parameter readlock to nolock. Use this connector option to set the readlock parameter to shared.