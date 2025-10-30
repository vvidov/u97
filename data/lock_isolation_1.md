[📋 Table of Contents](../toc.md)

---

# lock isolation

Set the isolation level for the database transactions of the connector. 

USYS$Mnemonic_PARAMS =  lock isolation : Level

USYS$Mnemonic_PARAMS =  iso : Level

![Note icon](../images/note_icon.gif)Note: Valid values for Level depend on the DBMS connector.

## Valid Values

Level is one of the following:

Table 1. Valid Values per Connector Long Value |  Short Value |  Meaning |  Applies To  
---|---|---|---  
repeatable read |  rr |  Highest level of isolation; has the most overhead and is the safest.  |  DB2, MSS, MQL, PGS, HAN , DBE, ORL   
read stability |  rs |  Equivalent to repeatable read. |  DB2, DBE, ORL, PGS ,   
serializable |  sl |  Equivalent to repeatable read. |  DB2, MSS, MQL, PGS, HAN , DBE, ORL   
read committed |  rc |  Medium level of isolation.  Default level for all connectors except DB2, DB2, DBE, and ORL |  MSS, MQL, PGS, HAN  
cursor stability |  cs |  Equivalent to read committed. Default for DB2, DB2, DBE, and ORL. |  DB2, DBE, ORL   
read uncommitted |  ru |  Lowest level of isolation; has the least overhead, but is considered unsafe regarding data consistency. |  MSS, MQL, PGS, HAN  
uncommitted read |  ur |  Equivalent to read uncommitted.  |  DB2, DBE, ORL   
statement level snapshot |  ss |  Usable only if you also set the read_committed_snapshot in the database to on. To do so, execute the following script:

     alter database MYDATABASE
    set read_committed_snapshot on
    with <termination>

|  MSS  
transaction level snapshot |  ts |  Usable only if you set the allow_snapshot_isolation in the database to on. To do so, execute the following script: 

     alter database MYDATABASE
    set allow_snapshot_isolation on

|  MSS  
  
![Caution icon](../images/caution_icon.jpg)Caution:

These names of these levels are defined by the SQL-92 standard. However, the names employed by different databases do not always correspond to these names. For example, DB2 defines repeatable read as serializable and read stability as repeatable read. Consult your database documentation for the terminology used by your database. 

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace |  DBE |  USYS$DBE_PARAMS  
Microsoft SQL Server connector |  MSS |  USYS$MSS_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
Oracle Lite |  ORL |  USYS$ORL_PARAMS  
PostgreSQL connector |  PGS |  USYS$PGS_PARAM  
SAP HANA connector |  HAN |  USYS$HAN_PARAM  
  
## Description

A higher isolation level reduces the types of concurrency effects that users may encounter, but requires more system resources and increases the chances that one transaction will block another. 

**Related Information**  

[Locking Support on DB2](DB2U_LOCKING_CONSID.md "Full Uniface locking support \(optimistic, cautious, and paranoid\) is available.")

[default locking](default_locking.md "Set the default locking strategy employed by Uniface.")

update isolation