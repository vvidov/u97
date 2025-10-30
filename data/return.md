[📋 Table of Contents](../toc.md)

---

# return

Exit from the Proc module, optionally returning a value to $status. 

return {Expression} 

## Parameters

Expressionexpression that evaluates to a value of any data type. The value is placed in $status (and automatically converted to a numeric if the data type is not numeric). To improve readability, parentheses (()) are often included as a part of Expression. 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
0  |  Expression is not present, or is converted from a data type that cannot be expressed as a number.   
>0  |  Value of Expression if it evaluates to a numeric.  
  
$procerror is 0. 

## Use

Allowed in all Uniface component types.

## Description

The return statement exits from the Proc module. 

If you use Expression to return a status, you should be aware that In many triggers, returning a negative value causes the cursor to remain in the field. For more information, see the descriptions of the individual triggers

The following example uses the return statement to prevent the user from quitting a modified form without confirming the action: 

     ; trigger Quit
    ; check for modifications: if no changes
    ; end and set $status = 0
    ; return (-1) prevents user from leaving form
    
    if ($formmod = 0)
       return
    else
       askmess "Data modified! Do you want to store? (Y/N)"
       if ($status = 1)
          store
          if ($status < 0)
             message "Store error number %%$status%%%"
             return (-1)
          endif
       else
          return (0) ;leave form without storing
       endif
    endif

Table 2. History Version |  Change  
---|---  
9.6.02 |  If Expression is specified, it can evaluate to any data type, not just numeric. To make use of this change, you must recompile your Proc code.   

**Related Information**  

[break](break.md "Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .")

[done](done.md "Exit from the Proc module without changing $status.")

[end](end.md "Marks the end of a Proc module, operation, or trigger.")

[exit](exit.md "Exits the current component instance and return to the previous or specified instance.")

[$status](status.md "Return or set the current condition code.")