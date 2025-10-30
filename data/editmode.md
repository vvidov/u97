[📋 Table of Contents](../toc.md)

---

# $editmode

Return or set the edit mode of a form component. 

$editmode {= EditType} 

## Parameters

EditTypevalues that determine the mode. See _Return Values_. 

## Return Values

Value  |  Meaning   
---|---  
0  | Edit mode, that is, values can be retrieved and changed  
1  | Query mode, that is, values can be entered as profile data, but retrieved values cannot be modified.  This mode can also be set using a run/query statement or by setting the QUERY instance property when the form is created with the newinstance statement.  
2  | Display mode, that is, values cannot be entered by the user.   
  
## Use

Allowed in form components. 

## Description

The $editmode function returns or sets the degree to which a user can change data on the form component. Setting $editmode has immediate effect. 

## Initial value

The initial value for $editmode is determined by how the form was activated and displayed:

  * Form activated with an instance property of DISPLAY=TRUE, $editmode returns 2 (Display mode). 

  * Form activated with an instance property of QUERY=TRUE, $editmode returns 1 (Query mode). 

  * Form has component type behavior Limited (that is, it is query only), $editmode returns 1 (Query mode). 

  * Form has been set in idle mode by being started by the display statement, $editmode returns 2 (Display mode). 

  * Form has been set in idle mode in any other way, then $editmode returns 0 (Edit mode). 

## Example: Setting Form to Display Mode 

The following example starts a form in display mode: 

    operation displayCustomer
    ; Start display mode for this form.
    
       $editmode = 2 ; DISPLAY
       edit/modal
    end

## Example: Changing from Edit Mode to Display Mode 

The following example shows how to change from edit mode to display mode: 

    operation doStore
       ;- store the data and
       ;- keep the user from making any more changes.
       store
       ;- TODO: error trapping ...
       $editmode = 2 ; DISPLAY
    end

**Related Information**  

edit

$interactive

newinstance

$runmode