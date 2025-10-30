[📋 Table of Contents](../toc.md)

---

# set

Set the value of the specified Proc function to 1 (TRUE). 

set LitProcFunctionName

## Parameters

LitProcFunctionNameliteral name of a Proc function, including the leading dollar sign ($). 

## Return Values

Table 1. Values Returned in $status  Value  |  Meaning   
---|---  
<0  | set cannot be used with LitProcFunctionName  
1  |  1, if LitProcFunctionName was successfully set.   
  
## Use

Allowed in all components; however, service, session service, entity service, and report components must not be self-contained. 

## Description

The set statement sets the value of the Proc function LitProcFunctionName to TRUE (1). It can be used only with functions where this is indicated in the Synopsis. 

## Example: set $occcheck

The following example uses set to change the value of $occcheck to TRUE (1): 

    ; trigger <Execute>
    ; set $occcheck to TRUE to enable checking
    
    name = $1
    retrieve
    set $occcheck(INVOICE)
    edit NAME

**Related Information**  

[reset](reset.md "Reset the value of the specified Proc function to 0.")