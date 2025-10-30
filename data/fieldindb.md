[📋 Table of Contents](../toc.md)

---

# $fieldindb

Return an indication if a field is a database field. 

$fieldindb{(Field)} 

## Parameters

Fieldfield name; optional; can be a literal nam, a string, or a variable, function, parameter or indirect reference to a field. It can optionally contain a qualified field name, for example MYFLD.MYENT. If omitted, the current field is used; in this case, $fieldindb can be used only in field-level triggers. 

## Return Values

Table 1. Values returned by $fieldindbValue  |  Meaning   
---|---  
1  |  The field is a database field (TRUE).   
0  |  The field is not a database field (FALSE).   
""  |  An error occurred.   
  
If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $fieldindbValue  |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The function $fieldindb returns an indication if a field is a database field, that is, if the Characteristics property of the component field is Database. 

## Example: Setting Video Attribute of a Field

The following Proc code causes MYFIELD to blink if it is a database field: 

    if ($fieldindb(MYFIELD.MYENTITY))
       fieldvideo MYFIELD.MYENTITY, "BLI"
    endif

**Related Information**  

$fieldname