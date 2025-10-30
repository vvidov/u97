[📋 Table of Contents](../toc.md)

---

# printbreak

Print the specified break frame. 

printbreak BreakFrameName

## Parameters

BreakFrameNamestring containing the name of the break frame whose Frame Gets Focus trigger is to be activated; can also be a field (or indirect reference to a field), a variable, or a function that evaluates to the string. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
0 | Frame Gets Focus trigger for the specified break frame returned a negative value.   
1 | Frame Gets Focus trigger for the specified break frame returned a positive value.  
  
Table 2. Values commonly returned by $procerror following printbreak Value  |  Error constant  |  Meaning   
---|---|---  
-401  |  <UMISERR_PRINT_BREAK> |  An error occurred during printbreak: 

  * Uniface is not printing ($printing != 1) 
  * printbreak encountered in a header or trailer frame 

## Use

Allowed in only in the Occurrence Gets Focus and Leave Printed Occurrence triggers of form and report components (and in service components that are not self-contained), . 

## Description

The printbreak statement prints the break frame BreakFrameName. This is a report-writing statement which allows you to: 

  * Print a break frame instead of a named area frame or entity frame. 

  * Include a break frame in the print file immediately after the occurrence that has just been printed. 

If the printbreak statement is issued when Uniface is not actually printing (that is, when $printing is 0), the statement is not executed and $status is set to -1. This allows report-like forms to be used interactively without having to override printbreak statements and recompile. It is better programming practice, however, to make a test on $printing. 

If the printbreak statement is used in a header or trailer frame, the statement is not executed and $status is set to -1. 

## Example: Ejecting a Page

The following example shows how to use $lines to trigger an eject if there is not enough room left to print information: 

    ; trigger : Leave Printed Occurrence
    ; entity : INVOICE
    ; compare date of next occurrence
    compare (DATE) from "INVOICE"
    
    ; if next date different
    if ($result = 0)
       ; if less than 5 lines left, start printing on new page
       if ($lines < 5)
          eject
       endif
       
    			; set date in Break Frame
    			DATE.DAYTOT = DATE.INVOICE
    
       ; print break frame for day total
       printbreak "DAYTOT"
    
       ; reset to zero for new day
       AMOUNT.DAYTOT = 0
    
       ; if less than 10 lines left, eject after printing break frame
       if ($lines < 10)
          eject
       endif
    endif
    return(0)

**Related Information**  

print

[$printing](printing.md "Return a status indicating whether the current component is printing.")

[Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md "To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.")