[📋 Table of Contents](../toc.md)

---

# $formmod

Return the modification status of data in the current form. 

$formmod

$formmod = Expression

set | reset $formmod

## Return Values

Table 1. Values returned in $formmod Value  |  Meaning   
---|---  
0  |  In the following cases: 

  * No field has been modified 
  * No occurrences have been added or removed 
  * No entities are painted on the form 

1  |  In the following cases: 

  * Any field in the component has been modified 
  * An occurrence has been added to or removed from the component 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

$formmod is a form-level function that tests the modification status of data in the form. 

Table 2. Proc Statements that Change $instancemod and $formmod Statement  |  Value of $instancemod and $formmod after statement |  Discussion   
---|---|---  
clear |  0  |    
clear/e |  0  |  If the only fields modified are in entities related to the cleared entity.   
No change  |  If the only fields modified are _not_ in entities related to the cleared entity.   
creocc |  1  |  Entity-level indicators are set for the created occurrence and its related entities.   
erase |  0  |    
erase/e |  0  |  If the only fields modified are in entities related to the erased entity.   
No change  |  If the only fields modified are _not_ in entities related to the erased entity.   
release |  0  |    
release/e |  0  |  If the only fields modified are in entities related to the released entity.   
No change  |  If the only fields modified are _not_ in entities related to the released entity.   
release/e/mod |  1  |    
release/mod |  1  |    
remocc |  1  |  Entity-level indicators are set only for the entity and its related entities.   
retrieve |  0  |  If the only fields that have been modified are in entities related to the retrieved entity.   
No change  |  If the only fields that have been modified are _not_ in entities related to the retrieved entity.   
retrieve/e |  0  |  If the only fields that have been modified are in inner entities related to the retrieved entity or in the retrieved entity itself.   
No change  |  If the only fields that have been modified are _not_ in entities related to the retrieved entity.   
store |  0  |    
store/e |  0  |  If the only modified fields are in entities related to the stored entity.   
No change  |  If the only modified fields are _not_ in entities related to the stored entity.   
  
You can also use $formmod as the target in the left-hand side of an assignment, for example: 

     $formmod=!$formmod

The value of $formmod is actually the inclusive OR of the values of the $occmod function for all the occurrences in the form.

## Example: Checking for Modifications in a Form 

In the following example, a Quit Proc code examines $formmod to determine if any modifications have been made on the form. If there have been modifications, the user is asked to confirm before the modifications are lost. 

If the user does not want to ^QUIT, the Proc code ends with a status code that prevents the form from ending; that is, the form remains displayed, and the user is able to ^ACCEPT the modifications. If the user does want to ^QUIT, the Proc code ends normally, allowing the form to end. 

     ; trigger: Quit
    
    if ($formmod = 0)
       return (0)
    else
       askmess "Please confirm QUIT (Y/N)"
       if ($status = 1)
          return (0)
       else
       ; -1 prevents end of edit session
          return (-1)
       endif
    endif

**Related Information**  

[$formdb](formdb.md "Return a value that indicates whether data in the current form has been retrieved from a database.")

[$formdbmod](formdbmod.md "Return the modification status of database fields in the current form.")

$instancedb

$instancedbmod

$instancemod