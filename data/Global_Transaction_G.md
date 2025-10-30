[📋 Table of Contents](../toc.md)

---

#  Global Transaction ('G') 

Provide Uniface with the DBMS-specific information that the TM needs to log on to the DBMS.

## Description

Uniface indicates which transaction protocol the TM is using. The connector provides the DBMS-specific information which is needed for the specified protocol. The XA protocol is supported. For more information on TM-controlled DBMS connectors see section 2.4 Global transactions and TM-controlled DBMS connectors. 

## From Uniface

The DBMS connector must be TM-capable, (TMCapable). The current path must be TM-controlled and the connector logon request has not yet been sent. 

Table 1. Information Available from UnifaceData Structure->Element | Description  
---|---  
uctrl->umisc | Transaction protocol used; XA for XA (X/Open DTP Model XA).   
  
## To Uniface

Table 2. Information supplied to Uniface protocol XA:Data Structure->Element | Description  
---|---  
uctrl->umisc |  Points to the address of the DBMSs resource manager switch structure. Each DBMS provides a DBMS-specific switch table of type xa_switch_t. For example, send the address of infx_xa_switch for INFORMIX-ONLINE. When both static and dynamic registration is possible, use static. For example, with Oracle8, static xaosw or dynamic xaoswd can be used.   
  
Table 3. Connector Request Return ValuesValue | Description  
---|---  
0 | Request was successful.  
-1 | Protocol not supported.   
-3 | Exceptional error.   
-9 | I/O server logon error.  
-16 | DBMS reported network error.