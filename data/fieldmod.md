[📋 Table of Contents](../toc.md)

---

# $fieldmod

Return the modification status of a field. 

$fieldmod{(Field)} 

## Parameters

Fieldfield name; optional; can be a literal name, or a string, variable, functiona, paraterm or indierct reference to a field. it can optionally contain a qualified field name, for example MYFLD.MYENT. If omitted, the current field is used. 

## Return Values

Table 1. Values Returned by $fieldmod Value  |  Meaning   
---|---  
1  |  Modified.   
0  |  Not modified.   
""  |  An error occurred.   
  
If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $fieldmod Value  |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
The function $fieldmod is set to 0 in the following circumstances:

  * Each time a component is restarted (except when the component has Keep Data in Memory clicked _on_). 

  * By the following statements:

    * clear
    * erase
    * release
    * reload
    * retrieve
    * store

## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

Events that cause a field to be recognized as modified include such things as: 

  * The user entering a retrieve profile in an empty field. (This means that $fieldmod can be set to 1 _before_ a retrieve has been performed.) 

  * The user changing the value of data that has been retrieved. 

  * Modification of a non-database occurrence made by a Proc assignment (=) without the /init switch. 

## Example: Calculating Total Price

The following example checks the value of $fieldmod for the field DISCOUNT. If the value has been modified, the field TOTAL_PRICE is recalculated. The processing takes place in the Leave Modified Occurrence trigger, as the value of TOTAL_PRICE depends on several fields. 

     ; trigger: Leave Modified Occurrence
    if ($fieldmod(DISCOUNT) = 1)
      TOTAL_PRICE = DISCOUNT * ORDER_SIZE * UNIT_PRICE
    endif

**Related Information**  

[$fieldendmod](fieldendmod.md "Return the modification status of a field when the field is exited.")