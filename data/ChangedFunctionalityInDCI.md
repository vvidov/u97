[📋 Table of Contents](../toc.md)

---

# Changed Functionality in the Database Connector Interface

The Uniface database connector interface is very stable and changes to it are infrequent. 

The following table lists the major changes that connector developers should be aware of when updating existing connectors.

Table 1. Changed and Obsolete Functionality Feature | Type | Explanation | Uniface Release  
---|---|---|---  
uctrl->uctrlid | Data Structure Field | Obsolete since Uniface Six. All references to this field can be replaced with the reference to uctrl itself.  | Uniface 7  
uiflst->type | Data Structure Field | Renamed and retyped to (unsigned short) uctrl->pack. Its contents are compatible with Uniface V7.2.  | Uniface 7.2  
uloadcb() | Service Function | Obsolete since Uniface Six. All calls (address translations) to uloadcb() can be removed. For example:  next = uloadcb(uctrl->uchfw) is now  next = uctrl->uchfw | Uniface 7  
uiodef.h | Header File |  Renamed to unidbm.h | Uniface 8  
uxstring.h | Header File |  Renamed to unistr.h | Uniface 8  
uicc.h | Header File |  Renamed to iccapi.h | Uniface 8  
Update | Connector Request | New return status (-2 UIOSERR_OCC_NOT_FOUND). This indicates that the specified record does not exist. | Uniface 8.2.02  
All connector requests, except for Logon, Logoff, Info Mode 0, Message, and Name table | Connector Requests | New return status (-9 UIOSERR_LOGON_ERROR ). This indicates that the database connection has been lost. User-defined database connectors should be updated to handle this predefined Uniface error class. For more information, see Error Handling. | Uniface 8.4.06 Uniface 9.1.02