[📋 Table of Contents](../toc.md)

---

# $instancedbmod

Return the modification status of database fields in the current component instance. 

$instancedbmod{(InstName)} 

## Parameters

InstNamename of component instance; optional; can be a literal name, a string, or a variable, function, parameter or indirect reference to a field containing the name. If omitted, the current instance is used. 

## Return Values

Table 1. Values returned in $instancedbmod Value  |  Meaning   
---|---  
""  |  An error occurred. $procerror contains the exact error.   
0  | 

  * No modifications have been made to database fields. 
  * No entities are painted on the component. 

1  |  Any field in the component instance that is defined as being a database field has been modified.  
  
Table 2. Values of $procerror Commonly Returned Following $instancedbmodValue  |  Error constant  |  Meaning   
---|---|---  
-57  |  <UACTERR_NO_INSTANCE> |  The named instance cannot be found in the component pool.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1105  |  <UPROCERR_INSTANCE> |  The instance name provided is not valid (For more information, see the newinstance Proc statement); for example, the argument contains incorrect characters.   
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. The InstName argument was omitted and one of the following occurred:  There is no current instance, for example, in the Application Execute trigger.  The current instance is a form started with run.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$instancedbmod is an instance-level function that tests whether any field in the specified instance that is defined as a database field has been modified. Other fields, such as dummy fields, do not affect $instancedbmod. 

(You could consider $instancedbmod to be the inclusive OR of the values of the $fieldmod function for all database fields in the instance. )

## Events Affecting $instancedbmod

Events that cause a field to be recognized as modified include such things as: 

  * The user entering a retrieve profile in an empty field. (This means that $instancedbmod can be set to 1 _before_ a retrieve has been performed.) 

  * The user changing the value of data that has been retrieved. 

  * Modification of a non-database field made by a Proc assignment (=) without the /init switch. 

Table 3. Statements that Change $instancedbmod and $formdbmod Statement  | Value of $instancedbmod and $formdbmod after statement |  Discussion   
---|---|---  
clear |  0  |    
clear/e |  0  |  If the only database fields modified are in entities related to the cleared entity.   
No change  |  If the only database fields modified are _not_ in entities related to the cleared entity.   
erase |  0  |    
erase/e | 0  |  If the only database fields modified are in entities related to the erased entity.   
No change  |  If the only database fields modified are _not_ in entities related to the erased entity.   
release/e/mod |  1  |  The modification status is set only for the specified entity and related entities. Consequently, Proc statements that reset the modification status for unrelated entities do not cause $instancedbmod to be set to 0. (Remember that $instancedbmod is evaluated as an inclusive OR for all entities in the instance.)   
release/mod |  1  |    
remocc |  1  |  If the removed occurrence is in the database. Entity-level indicators are set only for the entity and its related entities.   
No change  |  If the removed occurrence was added by the user and has not been stored.   
retrieve | 0  |  If the only database fields that have been modified are in entities related to the retrieved entity.   
No change  |  If the only database fields that have been modified are _not_ in entities related to the retrieved entity.   
retrieve/e | 0  |  If the only database fields that have been modified are in inner entities related to the retrieved entity or in the retrieved entity itself.   
No change  |  If the only database fields that have been modified are _not_ in entities related to the retrieved entity.   
store | 0  |    
store/e |  0  |  If the only modified database fields are in entities related to the stored entity.   
No change  |  If the only modified database fields are _not_ in entities related to the stored entity.   
  
For more information, see Effects of Proc Statements on Instance-Level Proc Functions.

## Example: Exit Application Menu Item

The following example is for an "Exit Application" menu item or command button of a parent form which may have any number of child forms. The module enables central checking of the modification status of all child forms. Without this module, each child form with unsaved data would produce a dialog box when the parent form is exited. The module also generates a list of unsaved instances to enable one-click saving of all the forms. 

    variables
       string unsaved
       string children
       string current_child
    endvariables
    
    unsaved = ""
    children = ""
    current_child = ""
    
    ; list all the children of the current form
    children = $instancechildren
    message "%%children%%%"
    while (children != "")
       getitem current_child, children, 1
       delitem children, 1
       selectcase $instancedbmod(current_child)
          case 0
          ; The child"s data is stored in the database
          ; Insert some code to shut the form
          case 1
             putitem unsaved, -1, current_child
       endselectcase
    endwhile
    
    ; Check if the parent form is saved
    if ($instancedbmod != 0)
       putitem unsaved, -1, $instancename
    endif
    
    ; are any items unsaved?
    if (unsaved !="")
       askmess "Data has not been saved on forms:%%^%\
       %%unsaved%%% %%^Do you wish to exit?"
       if ($status = 0)
          return -1
       else
          apexit
       endif
    else
       apexit
    endif

**Related Information**  

$instancedb

$instancemod