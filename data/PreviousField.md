[📋 Table of Contents](../toc.md)

---

# Previous Field

Location for handling the processing that should occur after the structure editor function ^PREV_FIELD, or ^FIELD (when the direction is Previous), is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| PFLD  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.  If $status is less than zero, the terminal beeps and the user cannot leave the field. However, the user is free to leave the field in a way that does not activate this trigger, for example, with a structure editor function such as ^PREV_FIELD or with the cursor keys.  
  
## Trigger Activation

The Previous Field trigger is activated by the structure editor functions ^PREV_FIELD or ^FIELD (when the direction is Previous), after the Leave Field trigger completes successfully. 

The Previous Field trigger is not activated when the cursor is moved with arrow keys or mouse click or by setting $prompt. 

## Description

This trigger is used for such things as controlling the prompting sequence of fields. Since the user can leave the field in a way that does not activate this trigger, this is not a good choice for data validation processing. 

Uniface handles the structure editor function ^PREV_FIELD in a slightly different way than ^NEXT_FIELD. By default, Uniface does not position the cursor on fields of an inner entity when ^PREV_FIELD is used. You can change the default functionality by setting $prompt to the previous field in the Previous Field trigger. 

You can use this trigger to change the default prompting sequence of fields. This is done by setting $prompt to the appropriate previous field. The following example skips the maiden name if the user enters a gender of M (for male): 

    ; trigger: Previous Field (of AGE)
    if (GENDER = "M") ; male, so skip maiden name
    $prompt = SURNAME
    endif
    ; otherwise, use default prompt sequence (e.g. MAIDEN_NAME)

**Related Information**  

[Field Gets Focus](FieldGetsFocus.md "For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

[Next Field](NextField.md "Location for handling the processing that should occur after the structure editor function ^NEXT_FIELD, or ^FIELD \(when the direction is Next\), is activated.")