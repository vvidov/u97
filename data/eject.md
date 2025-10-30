[📋 Table of Contents](../toc.md)

---

# eject

Eject a page when printing. 

eject

## Return Values

Table 1. Values returned in $statusValue | Description  
---|---  
-1 | An error occurred. $procerror contains the exact error.   
0 | eject was successful.   
  
Table 2. Values commonly returned by $procerror following eject Value  |  Error constant  |  Meaning   
---|---|---  
-1404  |  <UPROCERR_NO_PRINTING> |  Not printing (that is, $printing is 0). The eject statement is ignored.   
  
## Use

Allowed in presentation components (and in service components that are not self-contained), except in the Frame Gets Focus trigger of a header or trailer frame. 

## Description

The eject statement forces a page break and causes Uniface to continue printing on the following page. It is recommended to place the eject statement in either the Occurrence Gets Focus trigger or Leave Printed Occurrence. 

The eject statement is ignored in the following circumstances: 

  * Uniface is not printing (that is, $printing is 0). 

  * In the second or later occurrence of an entity that is painted with horizontal repetition. 

  * On an empty page. 

  * In the Frame Gets Focus trigger of a header or trailer frame. 

The following example starts a new page when the contents of the INVDATE field change: 

    ; trigger: Leave Printed Occurrence
    
    compare/next (INVDATE) from "INVOICE"    ;test if next date the same (or exists)
    if ($result = 0)                         ;if next date exists and not the same
       eject                                 ;start printing on new page
    endif

**Related Information**  

skip

[$printing](printing.md "Return a status indicating whether the current component is printing.")