[📋 Table of Contents](../toc.md)

---

# $formdbmod

Return the modification status of database fields in the current form. 

$formdbmod

## Return Values

Table 1. Values returned in $formdbmod Value  |  Meaning   
---|---  
0  | Field has not been modified; this can be because:

  * No database field has been modified 
  * No database occurrences have been added or removed 
  * No entities are painted on the form 

1  | Field has been modified; this can be due to:

  * A database field in a database entity has been modified 
  * An database occurrence has been added to or removed from the component 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

$formdbmod is a form-level function that tests whether any field that is defined as a database field has been modified. Other fields, such as dummy fields, do not affect $formdbmod. 

Statements that affect the value of $formdbmod are the same as those that affect $instancedbmod. 

The value returned by the function $formdbmod is determined in the same way as the value of $instancedbmod. (You could consider $formdbmod to be the inclusive OR of the values of the $fieldmod function for all database fields in the form.) 

This example uses $formdbmod to test whether database fields have been modified before allowing a form to be exited: 

    ; Quit trigger
    
    selectcase $formdbmod
       case 0
          exit
       case 1
          askmess "Some data has not been saved.%%^%\
          Do you wish to exit?"
          if ($status = 0)
             return -1
          else
             exit
          endif
    endselectcase

**Related Information**  

$formdb

$formmod

$instancedb

$instancedbmod

$instancemod