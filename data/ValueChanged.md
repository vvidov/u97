[📋 Table of Contents](../toc.md)

---

# Value Changed

Location for handling the processing that should occur after a user completes a change to the value of a field.

Characteristic | Description  
---|---  
Trigger abbreviation| VALC  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, the user cannot leave the field.  ![Note icon](../images/note_icon.gif)Note:  Returning a negative value does not cause the original value of the field to be restored; the changed value remains in place.   
  
## Trigger Activation

The Value Changed trigger is activated after the _user_ completes a change to the value of a field. When a field is modified for the first time, the Start Modification trigger of the field is activated. If the Start Modification trigger completes successfully, subsequent processing depends on the widget type defined for the field. 

  * For some widgets (such as drop-down lists, radio groups, list boxes, check boxes, and spin buttons), the Value Changed trigger is activated each time the user selects a value for the field. In other words, the widget activates the trigger. The Value Changed trigger is activated each time the user _selects_ a value, regardless of whether the selection is the current value or a new value. 

  * For other widgets (such as, edit boxes and unifields), the Value Changed trigger is activated only when the user tries to leave the field. 

  * User-defined widgets are free to activate this trigger. 

The Value Changed trigger is also activated before the Detail or Help triggers, when either the ^DETAIL or ^HELP structure editor function is used. 

The Value Changed trigger is _not_ activated if you use Proc code to change the value of a field. This is also true if the active path is changed by way of Proc statements such as $prompt, setocc, and so on. 

## Description

This trigger is provided to help developers make optimum use of widgets. When it is activated by a widget such as a drop-down list, it can be used for such things as updating the contents of related fields on the screen. 

The Value Changed trigger is activated as part of the current field processing. When the user leaves the field and the processing of the Value Changed trigger completes successfully, declarative definitions are then verified; this can result in the activation of an On Error trigger. After the declarative definitions have been verified, the data validation triggers are activated as needed, starting with the Leave Field trigger. 

## Widget Activates the Trigger

If the widget activates the Value Changed trigger, the Proc code in the trigger is processed with the following results: 

  * If Proc code in the trigger returns a positive value (for success), the Value Changed trigger is _not_ reactivated when leaving the field, unless the field is modified again. 

  * If Proc code in the trigger returns a negative value (for failure), the Value Changed trigger is reactivated when leaving the field before any data validation processing occurs. Once the Value Changed trigger has failed, the data must be corrected before the field can be left. 

## Widget Does Not Activate the Trigger

If the widget _does not_ activate the Value Changed trigger, the structure editor activates the Value Changed trigger as the field is left, before any data validation processing occurs. In this situation, the Value Changed trigger is activated when the user moves to another field, before declarative definitions are checked, and before the Leave Field trigger is activated. 

## Activating the Trigger When Leaving the Field

The structure editor activates the Value Changed trigger while leaving the field (before any data validation processing) if the following conditions are met: 

  * The user modified the field and the resulting Start Modification processing was successful. 

  * One of these conditions is met: 

  *     * The Value Changed trigger has already been activated (by the widget), but the Proc code in the Value Changed trigger returned a negative value. 

    * The widget did not activate the Value Changed trigger. 

**Related Information**  

[Start Modification](StartModification.md "Location for handling the processing that should occur whenever a user starts to modifiy a field.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.")