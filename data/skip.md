[📋 Table of Contents](../toc.md)

---

# skip

Skip the specified number of lines when printing. 

skip {Expression} 

## Parameters

Expressionnumber of lines to skip; can be a constant, field, variable, or function that can be converted to a whole non-negative number. The value will be truncated to form an integer value. If Expression is omitted or is 0, one line is skipped. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement executed successfully  
  
Table 2. Values Commonly Returned by $procerror Following skip Value  |  Error constant  |  Meaning   
---|---|---  
-1404  |  <UPROCERR_NO_PRINTING> |  Not printing (that is, $printing is 0). The skip statement is ignored.   
  
## Use

Allowed in all components; however, for service, session service, entity service components they cannot be self-contained. 

## Description

The skip statement skips the number of lines defined in Expression. 

The following rules are valid for skip: 

  * If Uniface is not printing ($printing is 0) when this statement is issued, it is ignored. 

  * If the number of lines to be skipped is more than the number of lines left on the page, Uniface issues an eject instead and begins printing again at the top of the following page. 

  * When Uniface encounters a skip statement, it is carried out immediately; no other triggers are activated in the current line. 

Negative expressions are not supported.

## Example: Skipping Lines When Printing 

The following example shows Proc code which causes Uniface to skip two lines if the invoice date in the next occurrence to be printed is not the same as the invoice date in the occurrence just printed. You are advised to test if Uniface is printing ($printing is 1), before using the skip statement, as shown here: 

    ; trigger <Leave Printed Occurrence>
    ; $printing checks if printing is in process
    
    if ($printing = 1)
       compare/next (INVDATE) from "INVOICE"
       if ($result = 0)
          skip 2
       endif
    endif

**Related Information**  

[eject](eject.md "Eject a page when printing.")

[$framedepth](framedepth.md "Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion")

[$lines](lines.md "Return the number of lines remaining on the current page.")

[$printing](printing.md "Return a status indicating whether the current component is printing.")

[$totlines](totlines.md "Return the total number of lines available on the page for printing.")

[Leave Printed Occurrence](Leave_Printed_Occurrence.md "Location for handling the processing that should occur after an occurrence is printed.")