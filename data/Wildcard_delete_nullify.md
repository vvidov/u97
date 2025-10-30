[📋 Table of Contents](../toc.md)

---

# Wildcard delete/nullify (*)

Delete or nullify a set of records.

## Description

The connector is responsible for any necessary locking. 

Mode | Description  
---|---  
Mode 0 |  Delete all records identified by the profile in the if list or where structure.   
Mode 1 |  Update the foreign key fields to NULL (the native missing value symbol of the DBMS) for all records identified by the value of the foreign key fields in the if list.   
  
## From Uniface

Preconditions realized by UnifaceThe table that the Wildcard is requested for is open. 

Table 1. Information Available from UnifaceData Structure->Element | Description  
---|---  
[uctrl](uctrl.md "Exchanges general information between Uniface and the connector, and describes a table.")->TMEnabled | Indicates whether the connector is TM-controlled.   
uctrl->udrv | Points to the connector workspace if a workspace was requested in the Info request.   
uctrl->udrvini | Unique identification of the current logon path.   
uctrl->ufldlst | Field list that describes all the fields in the table.   
uctrl->uiflst | Identifies the record to be updated.   
uctrl->uwlist | Identifies the records to be deleted or nullified for ISAM-like DBMSs.   
  
## To Uniface

Table 2. Connector Request Return ValuesValue | Description  
---|---  
0 | Wildcard delete/nullify was successful.   
-3 | Exceptional error.   
-9 | I/O server logon error.  
-16 | DBMS reported network error.   
  
When the connector request return value is less than 0, an error code must be supplied in uctrl->udrverr. 

## Service Functions

  * [uhitchk](uhitchk.md "Determines if a record matches the profile specified in the uiflst structure and the uwhrlst structure.")Checks if a record matches the specified selection profile. 

  * [unullify](unullify.md "Updates the fields appearing in the if list to NULL in the general I/O buffer.")Sets the foreign key fields in the iflist to NULL. 

  * [uready](uready.md "Informs the connector whether it needs to continue searching through the preferred index")Can be used with an ISAM-like DBMS in combination with uhitchk, to stop searching through the preferred index. 

## TM-Controlled Connectors

TM-controlled DBMS connectors are not allowed to begin, commit or rollback transactions. For more information, see [Global Transactions and TM-Controlled Database Connectors](Global_transactions_and_TM_controlled_DBMS_connectors.md "Transactions can be controlled by Uniface via a DBMS connector, in which case they are local transactions, or by a 3rd party transaction manager , in which case they are global transactions. When a transaction manager is used, the Uniface database connector is referred to as being TM-controlled.").