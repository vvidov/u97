[📋 Table of Contents](../toc.md)

---

# PRINTER

The application model PRINTER contains the single entity, PRATT. All applications, except those which never print, access the table or file associated with PRATT.PRINTER on the path $SYS. 

Table 1. Entities of the Application Model PRINTER Entity  |  Can create overflow table or file?  |  Description   
---|---|---  
PRATT  |  N  |  Print job models.   
  
## PRATT.PRINTER

PRATT contains the definitions for your print job models. Each occurrence is identified by the name of the model.