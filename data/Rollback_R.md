[📋 Table of Contents](../toc.md)

---

# Rollback ('R')

Roll back the transaction. 

## Description

Roll back the transaction on the current logon path. If the DBMS does not support Rollback, return 0 to Uniface. 

Connectors that are TM-controlled (uctrl->TMEnabled = 1) will not receive any Commit or Rollback requests.

## From Uniface

Preconditions realized by UnifaceThe connector is logged on to the DBMS. 

Table 1. Information Available from UnifaceData Structure->Element | Description  
---|---  
uctrl->iobuf | Points to the general I/O buffer.   
uctrl->sqlbuf | Points to the SQL buffer.   
uctrl->uchfw | Uniface virtual address of the next control block.   
uctrl->uchbw | Uniface virtual address of the previous control block.   
uctrl->udrvini | Unique identification of the current logon path.   
uctrl->udrvnum | Connector sequence number.   
uctrl->ulock | Lock indicator.   
  
## To Uniface

The Rollback request is provided with a dummy control block. This control block does not describe a table and it does not have an associated connector workspace. 

If the connector maintains the field uctrl->ulock and the Rollback has succeeded, uctrl->ulock must be set to 0 for every control block that meets all the following criteria: 

  * It is for the DBMS driven by this connector (uctrl->udrvnum equals udrvnum in the first control block). 

  * It belongs to the current logon path (uctrl->udrvini equals udrvini in the first control block). 

  * The corresponding table is open (uctrl->uopen is greater than 0). 

Table 2. Connector Request Return ValuesValue | Description  
---|---  
0 | Commit was successful.   
-3 | Exceptional error.   
-9 | I/O server logon error.  
-16 | DBMS reported network error.   
  
If the connector request return value is less than 0, an error code must be supplied in uctrl->udrverr. 

## Service Functions

Not applicable. 

## Extra Information

See the extra information in [Commit ('C')](Commit_C.md "Commit the transaction on the current logon path. If the DBMS does not support Commit, return 0 to Uniface."). 

## TM-Controlled Connectors

Connectors that are TM-controlled (uctrl->TMEnabled=1) do not receive any Commit or Rollback requests. The TP monitor sends these requests directly to the DBMS. Therefore, TM-controlled DBMS connectors cannot perform resource management and internal administration when a transaction has ended. Also, TM-controlled DBMS connectors cannot administer uctrl->ulock. For more information, see [Global Transactions and TM-Controlled Database Connectors](Global_transactions_and_TM_controlled_DBMS_connectors.md "Transactions can be controlled by Uniface via a DBMS connector, in which case they are local transactions, or by a 3rd party transaction manager , in which case they are global transactions. When a transaction manager is used, the Uniface database connector is referred to as being TM-controlled.").