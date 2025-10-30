[📋 Table of Contents](../toc.md)

---

# reset

Reset the value of the specified Proc function to 0. 

reset LitProcFunctionName

## Parameters

LitProcFunctionNameliteral name of a Proc function, including the leading dollar sign ($). 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
<0  |  reset cannot be used with LitProcFunctionName  
0  |  LitProcFunctionName was successfully reset.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The reset statement resets the value of the Proc function LitProcFunctionName to FALSE (0). It can be used only with functions where this is indicated in their documentation. 

## Example: Resetting $formmod

The following example sets the CITY field in a form, then resets the component instance modification indicator, $formmod: 

     ; trigger <Execute>
    city = "New Orleans"  ; this sets $formmod to 1
    reset $formmod
    edit NAME

**Related Information**  

set