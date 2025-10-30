[📋 Table of Contents](../toc.md)

---

# Leave Field

Trigger that defines what happens after a user successfully leaves a field (that is, after all data validation checks have completed without error); a negative return value prevents the user leaving the field. 

Characteristic | Description  
---|---  
Trigger abbreviation| LFLD  
Default Proc| udefault.xml  
Default action|    
Return values|  If $status is less than zero, the user cannot leave the field.  If the field has not been modified, the terminal beeps. If the field has been modified, the terminal does not beep.   
  
## Trigger Activation

Activation events:  | User moves the cursor out of the field that has focus Current field is changed with the $prompt function.  ![Note icon](../images/note_icon.gif)Note:  In an interactive session, this trigger is activated regardless of whether or not the user has modified the field.   
---|---  
Preconditions: | Successful completion of declarative validation and the ValidateField trigger   
  
![Note icon](../images/note_icon.gif)Note: The LeaveField trigger is _not_ activated by the setocc statement.

## Description

This trigger is typically used for such things as calculations and running another form. It is activated whenever the active path changes. You can use the Proc function $fieldendmod to check whether the field has been modified by the user. (This function is only valid in the LeaveField trigger. )

For example, in a field containing money data, you might want to calculate the sales tax and assign that to the relevant field. Use $fieldendmod to first check the modification status of the field, saving unnecessary processing if the data has not been modified. 

If you want to change the order in which Uniface prompts for fields, use the Next Field and Previous Field triggers rather than using $prompt in this trigger. 

The LeaveField trigger is one of the LeaveObject group of triggers (LeaveField, LeaveModifiedKey, and LeaveModifiedOccurrence) that work in combination with the ValidateObject triggers to handle all the processing that should take place when a user modifies the active path. In general, the LeaveObject triggers are used for user interface and calculation functionality; the ValidateObject triggers are intended to handle data validation and error trapping. 

The following example automatically recalculates the value of a computed field whenever one of the fields in the computation is modified. The example ensures that the non-database field ELAPSED_TIME is recalculated whenever the user modifies the START_TIME or END_TIME fields. The Proc code to do this is contained in the Leave Field triggers of START_TIME and END_TIME: 

    ; trigger: Leave Field (of END_TIME)
    ELAPSED_TIME = END_TIME - START_TIME

And: 

    ; trigger: Leave Field (of START_TIME)
    ELAPSED_TIME = END_TIME - START_TIME

**Related Information**  

Validation Process Flow

Leave Modified Key

Leave Modified Occurrence

Validate Field