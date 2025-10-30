[📋 Table of Contents](../toc.md)

---

# Next Field

Location for handling the processing that should occur after the structure editor function ^NEXT_FIELD, or ^FIELD (when the direction is Next), is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| NFLD  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Next Field trigger is activated by the structure editor functions ^NEXT_FIELD or ^FIELD (when the direction is Next), after the Leave Field trigger completes successfully. 

This trigger is _not_ activated when the cursor is moved with arrow keys or mouse clicks, or by setting $prompt. 

## Description

This trigger is used for such things as controlling the prompting sequence of fields. Since the user can leave the field in a way that does not activate this trigger, this is not a good choice for data validation processing. 

You can use this trigger to change the default prompting sequence of fields. This is done by setting $prompt to the next appropriate field. The following example prompts for a maiden name if the user enters a gender of F (for female): 

    ; trigger: Next Field (of GENDER)
    if (GENDER = "F") ; female, so prompt for maidenname
    $prompt = MAIDEN_NAME
    endif
    ; otherwise, use default prompt sequence

**Related Information**  

[Field Gets Focus](FieldGetsFocus.md "For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

Previous Field