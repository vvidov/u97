[📋 Table of Contents](../toc.md)

---

# DBMS Path

DBMS path assignment to use when storing occurences of this entity. 

Attribute | Value  
---|---  
Physical Property Name| U_DBMS  
Property Type| choice  
Value | Representation | Description  
---|---|---  
DEF| DEFAULT| Default path assignment ($DEF)  
Code| RDBMS| DBMS path assignment for the selected RDBMS, such as Oracle (ORA), Solid (SOL), and so on.  
ODn| ODBC Data Source| ODBC path assignment (OD0, OD1, OD2)  
TXT| Text Files| TXT path assignment  
SEQ| Sequential Files| SEQ path assignment  
UDn| User-Defined| User-defined path (UD0UD9)  
SYS| System| Path specified by the $SYS path assignment  
XML| XML Format| XML path assignment  
TRX| TRX Format| TRX path assignment  
UUU| UOBECT| Path specifed by $UUU  
  
## Description

Select a data store from the drop-down list. 

The actual database and location to be used in storing data are specified in the application's assignment file. This property just defines the assignment setting to be used.

**Related Information**  

Paths and Path Assignments