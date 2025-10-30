[📋 Table of Contents](../toc.md)

---

# $fieldinfo

Return information about a field. 

$fieldinfo(Field, Topic)

## Parameters

  * Fieldfield name; can be a literal name, a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. Fieldcan optionally contain a qualified field name, for example MYFLD.MYENT. 

  * Topicvalid topic name; one of: CHARACTERISTIC, DATATYPE, PAINTED, or SYNTAX; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The topic name is not case-sensitive; you can use uppercase or lowercase letters, or any combination of these, to increase readability. 

## Return Values

Table 1. Values Returned by $fieldinfo per Topic Topic  |  Return Value   
---|---  
CHARACTERISTICS |  One of the following strings, as appropriate: Database, Not in database, Control, or Boilerplate  
DATATYPE |  One of the following strings, as appropriate: Boolean, Date, Datetime, Float, Image, LinearDate, LinearDatetime, LinearTime, Numeric, Raw, String, or Time  
PAINTED |  1 if Field is painted (TRUE)  0 if Field is not painted (FALSE)   
SYNTAX |  Associative list of applicable field syntax codes, as defined in the Repository. Only the following codes can be returned: HID, NED, NDI, NPR and DIM The returned value is not affected by fieldsyntax or $fieldsyntax.   
  
An empty string ("") is returned if an error occurred, in which case, $procerror contains a negative value that identifies the exact error.

Table 2. Values of $procerror Commonly Returned Following $fieldinfo Value  |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD  |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1110  |  UPROCERR_TOPIC |  Topic name not known.   
  
## Use

Allowed in all Uniface component types.

## Description

This function is especially useful in writing generalized operations and global Procs where the information needs to be determined at run time rather than built into the component. 

## Example: $fieldinfo

In the following example, the initial value for a field is removed before retrieving, whenever that field is not painted: 

     ; CUS_TYPE.CUSTOMER has initial value "Normal"
    ; If field is not painted, remove the initial value before retrieving
    
    if ($dbocc = 0) ; not a db occurrence
       if ($fieldinfo(CUS_TYPE.CUSTOMER, "PAINTED") != 0)
          CUS_TYPE.CUSTOMER/init = ""
       endif
    endif
    retrieve

**Related Information**  

[$entinfo](entinfo.md "Return information about an entity.")

$fieldsyntax