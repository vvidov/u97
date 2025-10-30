[📋 Table of Contents](../toc.md)

---

# $fielddbvalue

Return the original value of a field as it was retrieved from the database. 

$fielddbvalue{(Field)} 

## Parameters

Fieldfield in the current occurrence of the current entity; optional; can be a literal name, or a string, variable, function, parameter, or indirect reference to a field. It can optionally contain a qualified field name, for example MYFLD.MYENT. If omitted, the current field is used. 

## Return Values

  * Original field value as retrieved from the database.

  * Empty string ("") if an error occurs; $procerror contains a negative value that identifies the exact error. However, if the original field value is empty, $procerror is also empty. 

Table 1. Values of $procerror Commonly Returned Following $fielddbvalue Value  |  Error constant |  Meaning  
---|---|---  
-1101  |  UPROCERR_FIELD |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1102  |  UPROCERR_ENTITY |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in form, service, and report components 

## Description

The $fielddbvalue function is successful only if the occurrence was retrieved from a database and Field is a valid database field. 

![Note icon](../images/note_icon.gif)Note: Do not use $fielddbvalue in the Delete trigger. This will lead to problems such as infinite looping or an incorrect value for $fielddbvalue.

If you need to access field values while deleting occurrences:

  * In forms, program validation in the Remove Occurrence trigger before the remocc statement. 

  * In services and reports, program validation before the store statement.

## Example: Using $fielddbvalue

The following example can be used in the Validate Field trigger of a field in an entity service: 

     ;trigger Validate Field 
    vDbField = $fielddbvalue(F1)
    if (!vDbField && !$procerror)
       if ($abs(F1 - vDbField)/F1 > 10)
          return (-1) ;too big a change
       endif
    endif
    end