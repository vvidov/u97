[📋 Table of Contents](../toc.md)

---

# Write ('W')

Insert a new record.

## Description

Insert a new record in the table. 

If the DBMS supports PRAs, Fetch the address of the inserted record. 

Build the primary key of the inserted record. Add the primary key and, if available, the PRA to the hitlist by means of the uaddhit service function. 

## From Uniface

Preconditions realized by UnifaceThe table that the Write is requested for is open. 

Table 1. Information Available from UnifaceData Structure->Element | Description  
---|---  
[uctrl](uctrl.md "Exchanges general information between Uniface and the connector, and describes a table.")->TMEnabled | Indicates whether the connector is TM-controlled.   
uctrl->udrv | Points to the connector workspace if a workspace was requested in the Info request.   
uctrl->udrvini | Unique identification of the current logon path.   
uctrl->iobuf | Points to the general I/O buffer which contains the data to insert.   
uctrl->udatlen | Length of the data pointed to by uctrl->iobuf.   
uctrl->ufldlst | Field list that describes all the fields in the table.   
uctrl->vsfnr | If vsfnr equals 0, this indicates that segmented fields do not have to be inserted, otherwise they do have to be inserted.   
  
## To Uniface

Table 2. Connector Request Return ValuesValue | Description  
---|---  
0 | Commit was successful.   
-6 | Exceptional error.   
-7 | Write failed due to duplicate primary key.   
-9 | I/O server logon error.  
-16 | DBMS reported network error.   
  
When the connector request return value is less than 0, an error code must be supplied in uctrl->udrverr. 

## Service Functions

  * [ubldprm](ubldprm.md "ubldprm builds the concatenated primary key for a record.")Build the primary key. 

  * [uaddhit](uaddhit.md "Adds an entry to the Uniface hitlist, or updates an existing one.")Add a record to the hitlist. 

## Extra Information

Uniface assumes that the DBMS checks the uniqueness of keys in unique indexes (Uniface primary key and candidate keys). 

When the connector has to insert segmented fields (vsfnr is not equal to 0), the segments of the segmented field have to be obtained directly from the Uniface kernel using the [ugetblob](ugetblob.md "Get segmented data from the Uniface kernel.") service function.

## TM-Controlled Connectors

TM-controlled connectors are not allowed to begin, commit or rollback transactions. For more information, see [Global Transactions and TM-Controlled Database Connectors](Global_transactions_and_TM_controlled_DBMS_connectors.md "Transactions can be controlled by Uniface via a DBMS connector, in which case they are local transactions, or by a 3rd party transaction manager , in which case they are global transactions. When a transaction manager is used, the Uniface database connector is referred to as being TM-controlled.").