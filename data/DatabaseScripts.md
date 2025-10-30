[📋 Table of Contents](../toc.md)

---

# Database Scripts

For most supported databases, Uniface provides a set of SQL scripts to create the tables required for a Uniface Repository, and ensure their referential integrity. Depending on the database, other scripts may be provided. 

The file header provides some information about the use of these scripts and the connector options used to create them. 

![Note icon](../images/note_icon.gif)Note: If other options are in effect for your database, the scripts may not be usable. 

## Naming Conventions

Script names follow a common naming convention: dddvrmt#.sql

  * ddddriver mnemonic (such as mss for SQL Server, or ora for Oracle) 

  * vrdriver version (such as 4x for the 4.x connectors)

  * mRepository model name; one of: ()

    * d = DICT
    * p = PRINTER
    * a = STATE
    * s = SYSENV 
    * t = TEXT
  * ttype of script

    * t = Create table
    * c = Create referential integrity 
    * d = Drop referential integrity 
    * v = Verify referential integrity 
  * # for the Create Table script of some databases, a number indicating the mapping

![Note icon](../images/note_icon.gif)Note:  Sybase also has a type PD script which upgrades procedures.

Table 1. Common Database Scripts. 

  * dddconnector mnemonic
  * vrconnector version

Script |  Repository Model  
---|---  
DICT |  PRINTER |  STATE |  SYSENV |  TEXT  
Create table |  dddvrdt.sql |  dddvrpt.sql |  dddvrat.sql |  dddvrst.sql |  dddvrtt.sql  
Create referential integrity |  dddvrdc.sql |  dddvrpc.sql  |  dddvrac.sql |  dddvrsc.sql  |  dddvrtc.sql   
Verify referential integrity |  dddvrdv.sql  |  dddvrpv.sql |  dddvrav.sql |  dddvrsv.sql |  dddvrtv.sql  
Drop referential integrity |  dddvrdd.sql |  dddvrpd.sql |  dddvrad.sql |  dddvrsd.sql  |  dddvrtd.sql   
  
## Distributed Scripts

The following table indicates the scripts that are provided for each supported database. 

Table 2. Script Support Connector |  Create Table |  Create Referential Integrity |  Verify Referential Integrity |  Drop Referential Integrity |  Other Scripts  
---|---|---|---|---|---  
DB2 |  Yes |  Yes |  Yes |  Yes |  No  
DB2 iSeries |  Yes |  No |  No |  No |  No  
DBE 1 |  No |  No |  No |  No |  No  
EDB 1 |  No |  No |  No |  No |  No  
Informix |  Yes |  Yes |  Yes |  Yes |  No  
Open Ingres |  Yes |  Yes |  Yes |  Yes |  No  
MS SQL Server |  Yes 2 |  Yes |  Yes |  Yes |  No  
MS SQL Server Mobile/Compact 1 |  No |  No |  No |  No |  No  
MySQL |  Yes |  Yes |  No |  No |  No  
ODBC |  No |  No |  No |  No |  No  
Oracle 3 |  Yes |  Yes |  Yes |  Yes |  No  
Oracle Lite 1 |  No |  No |  No |  No |  No  
PostgreSQL |  Yes |  Yes |  Yes |  Yes |  No  
Rdb |  Yes |  Yes |  Yes |  Yes |  Yes  
RMS |  No |  No |  No |  No |  No  
SAP Hana |  No |  No |  No |  No |  No  
Sequential 4 |  No |  No |  No |  No |  No  
solidDB |  Yes 2 |  No |  No |  No |  No  
SQLite |  Yes |  No |  No |  No |  No  
Sybase 5 |  Yes |  Yes |  Yes |  Yes |  Yes  

**Related Information**  

Uniface Repository

____________________

1|  Not suitable as Uniface Repository, so no scripts are provided  
---|---  
2|  Two Create table map scripts are provided.  
---|---  
3|  For more information, see SQL Scripts for Oracle.  
---|---  
4|  Tables are created on the fly  
---|---  
5|  For more information, see SQL Scripts for Sybase.  
---|---