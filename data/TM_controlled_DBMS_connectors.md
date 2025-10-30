[📋 Table of Contents](../toc.md)

---

# TM-Controlled DBMS Connectors

A database connector can be controlled by a transaction manager only if it is TM-capable. 

Connectors indicate whether or not they support this feature via uinfo->TMCapable in the information request. 

Connectors that provide TM support can be included in either local or global (TM-controlled) transactions. This is determined at run time. If the DBMS connector path is included in the paths within a TM section of the server assignment file, the connector is TM-controlled. 

The Uniface kernel indicates whether a connector is TM-controlled with uctrl->TMEnabled. TM-controlled DBMS connectors cannot initiate begin, commit or rollback transactions. 

## Requirements for TM-Controlled DBMS Connectors

The following is a list of requirements for TM-controlled connectors: 

  * The DBMS must support the XA (X/Open DTP model) protocol. 

  * The connector must not connect to or disconnect from the DBMS even when the connector receives Logon and Logoff requests. These requests are provided so that the connector can perform any necessary internal administration and resource management. The transaction manager connects to and disconnects from the DBMS. 

  * The DBMS connector must not begin any local transactions after the connector logon request is completed. 

  * The Uniface kernel does not issue any DBMS connector commit or rollback requests. Therefore, TM-controlled connectors cannot perform resource management and internal administration during these requests. 

  * The connector must support the Global Transaction, (G) request. 

  * Cursors may not remain open after a transaction has ended. Therefore, the DBMS must be configured so that it implicitly closes all open cursors during global commits and rollbacks. 

  * If the connector sets a time-out for locks, it must be greater than or equal to the value set by the transaction manager. 

  * The DBMS connector must be on a server which is controlled by a transaction manager. 

## Starting Global Transactions

Global transactions are started on a Proc instruction activate call. Global transactions are also started on data manipulation in a component with TX mode set to Requires new transaction in the Uniface Signature Editor. 

**Related Information**  

uinfo

uctrl

[activate](activate.md "Starts an operation on a specified component.")