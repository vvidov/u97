[📋 Table of Contents](../toc.md)

---

# Transaction Manager Control

##  TM-Controlled Logon

If the path is TM-controlled, the Uniface kernel will request the following for a new logon path : 

  1. Transaction protocol usedthe Uniface kernel calls the TM connector via the TM interface and requests the identification of the transaction protocol used by the TM connector. This allows support for various protocols, such as XA. 

  2. Info (I) information requestthe Uniface kernel sends an I request to the DBMS connector via the TM interface. The DBMS connector then indicates if it supports global transactions (uinfo->TMCapable). 

  3. Global Transaction (G) global transaction requestthe DBMS connector is called with a new connector request. Via the TM interface, the Uniface kernel sends an indication of which protocol is being used, for example XA, and the DBMS connector returns information which the TM connector needs. 

  4. TM logonif the transaction manager has not already connected, the Uniface kernel via the TM interface calls the TM connector to connect to the DBMS. 

  5. Logon (L) logon requestvia the TM interface, the Uniface kernel sends a logon request with uctrl->TMEnabled set to true which indicates that a logon connection already exists. The DBMS connector only needs to perform internal administration and DBMS configuration. The DBMS connector has to get the logon handle for the DBMS connection. 

All further DBMS connector requests have uctrl->TMEnabled set, and no local transactions (ones which are not controlled by the transaction manager) are allowed. 

##  TM-Controlled Logoff

The following steps occur during a logoff for TM-controlled paths: 

  1. Logoff (A) logoff requestuctrl->TMEnabled is set to true. The DBMS connector must perform any necessary internal administration, but it must not disconnect from the DBMS. The DBMS connector must stop using the DBMS logon handle it received during the logon request. For some DBMSs, this may mean releasing the handle. 

  2. TM logoffthe Uniface kernel via the TM interface may call the TM connector to have the connector send a request to the transaction manager to disconnect from the DBMS. 

##  TM-Controlled Commit and Rollback

When a path is TM-controlled, the commit and rollback requests are issued to the TM connector, which sends the request to the transaction manager. The Commit and Rollback requests are not sent to the DBMS connector. 

## SQL Instructions

If a TM-controlled DBMS connector is running, begin, commit and rollback instructions are managed by the transaction manager rather than the DBMS connector. When the Proc instructions commit and rollback are issued, they are not passed to the DBMS connector but to the TM connector. 

If the path is TM-controlled, the begin, commit, and rollback instructions should not be used in the SQL workbench, nor in the sql Proc statement .