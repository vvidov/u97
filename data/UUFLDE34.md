[📋 Table of Contents](../toc.md)

---

# Define Component Field Trigger Updates

Define global updates for the Proc code in component field triggers. 

Select the triggers you want to modify and enter the Proc code for the trigger in the adjacent field. If you select a trigger and do not enter Proc code, all instances of the trigger will be cleared when applied.

![Caution icon](../images/caution_icon.jpg)Caution:

The updates are applied to all entities retrieved in the Global Updates form. Changes you make can significantly alter the behavior of your application. Once changes have been applied and saved, they cannot be revoked.

## Fields

Table 1. Field-Level TriggersTrigger | Description  
---|---  
[Field Gets Focus](FieldGetsFocus.md "For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.") | Handle the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.  
[Start Modification](StartModification.md "Location for handling the processing that should occur whenever a user starts to modifiy a field.") | Handle the processing that should occur whenever a user starts to modifiy a field.  
Value Changed | Handle the processing that should occur after a user completes a change to the value of a field.   
[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.") | Define what happens after a user successfully leaves a field.  
[Next Field](NextField.md "Location for handling the processing that should occur after the structure editor function ^NEXT_FIELD, or ^FIELD \(when the direction is Next\), is activated.") | Handle the processing that should occur after the structure editor function ^NEXT_FIELD, or ^FIELD (when the direction is Next), is activated.   
[Previous Field](PreviousField.md "Location for handling the processing that should occur after the structure editor function ^PREV_FIELD, or ^FIELD \(when the direction is Previous\), is activated.") | Handle the processing that should occur after the structure editor function ^PREV_FIELD, or ^FIELD (when the direction is Previous), is activated.  
[Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.") | React to ^DETAIL structure editor function, field level.   
[Format](Format.md "Activated before displaying or printing the field, and after Deformat.") | Format data before before displaying or printing the field, and after Deformat.   
[Deformat](Deformat.md "Used for temporarily converting the format of data in a field from an external format into an internal format and making that reformatted data available for processing purposes.") | Temporarily convert the format of data in a field from an external format into an internal format and make that reformatted data available for processing purposes.   
[Help (Field)](Help2.md "Location for reacting to user's request for online help, field level.") | Process user's request for online help.   
[Menu (Field)](Menu4.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.") | Handle the processing that should occur after the structure editor function ^MENU is activated.   
[Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.") | Decrypt data for a field when reading from the database, so you can implement secure systems.   
[Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.") | Encrypt data in a field when writing to the database, so you can implement secure systems.   
[On Error (Field)](OnError2.md "Location for handling field-level errors.") | Handle field-level errors.   
[Local Proc Modules, field level](LocalProcModules3.md "Location for defining field-level Proc modules.") | Define field-level Proc modules.  
  
## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")