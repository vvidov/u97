[📋 Table of Contents](../toc.md)

---

# step size

Set the number of rows the connector selects from the DBMS in each step of the Uniface stepped hitlist. 

USYS$Mnemonic_PARAMS = step size : Number | single

USYS$Mnemonic_PARAMS = step : Number | single

## Description

This option specifies the step size of the Uniface stepped hitlist mechanism. The number specified must be in the range from 0 through 32,767. If you specify 0, the stepped hitlist mechanism is disabled, causing Uniface to internally finish the hitlist each time, before returning control to the application. 

If not specified, the step size usually defaults to 10. However, for SQLite, it defaults to 0. For more information, see [Locking Support for SQLite](SLE_Locking.md "The SQLite database has very limited support for concurrency. This has implications for the default locking strategy, hit list behavior, and transaction length.").

![Note icon](../images/note_icon.gif)Note:  If printing large amounts of data in batch mode with the Clear (C) printing option, it is not advisable to disable the stepped hitlist. Without the stepped hitlist, Uniface would have to select everything before starting to format the print file; the time gained with the C option would be lost. 

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector version U3.x |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
ODBC connector |  ODx |  USYS$ODx_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
PostgreSQL |  PGS |  USYS$PGS_PARAMS  
solidDB connector |  SOL |  USYS$SOL_PARAMS  
SQLite |  SLE |  USYS$SLE_PARAMS  
  
## Example: step size

     USYS$MSS_PARAMS step size : 100

**Related Information**  

[Stepped Hitlists](Stepped_hitlist.md "Uniface uses the Select request to create a partially built hitlist called a stepped hitlist. This mechanism ensures that a limited number of occurrences are fetched from the database, even though a large number of occurrences match the retrieve profile entered by the user.")