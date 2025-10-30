[📋 Table of Contents](../toc.md)

---

# On Error (Entity)

Location for handling entity-level errors. 

Characteristic | Description  
---|---  
Trigger abbreviation| ERRE  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the standard error message for the error that activated the trigger is displayed.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The On Error trigger is activated when an entity-level errors occurs. 

## Description

You can use this trigger to define what should happen when errors occur. The error number that activated the On Error trigger is available in $error. Common errors are shown in the table. 

Table 1. Common error codes found in the entity-level On Error trigger $error  |  Default message   
---|---  
0102  |  Not enough occurrences in entity Entity.   
0103  |  Too many occurrences in entity Entity.   
0118  |  More occurrences are not allowed.   
0139  |  Entity EntityA still has restricted links to EntityB.   
0147  |  Validation failed for key.   
0153  |  Validation failed for occurrence.   
0148  |  First occurrence.   
0149  |  Last occurrence.   
2004  |  No modifications allowed on occurrence of this entity.   
2009  |  Occurrence locked.   
2012  |  Occurrence in form does not match database occurrence.   
2013  |  Occurrence does not exist.   
  
When the message appears, the actual entity name is substituted for Entity. The default message is available in $text; for example, $text("%%$error") returns the default message text. 

The processing associated with these error situations can be customized by adding Proc code to this trigger to check the value of $error and act accordingly. The default contents of this trigger are shown below: 

    ; Include a block like the one shown below at the end of any
    ; Proc written in this trigger.
    ; . . .
    ; if ($error = 0139)
    ;    putmess $text(0139)
    ;    return (-1)
    ; else
    ;    message $text("%%$error")
    ;    return (-1)
    ; endif

You can customize the contents of the trigger to make the error messages more meaningful or specific to the end user. 

## Web Applications

In Web applications, if the On Error trigger is empty, Uniface sets the default code to $occproperties(Entity)="errormsg=$text(%%$error), but only if the trigger has been fired due to a validation error for a field or key. 

    ; trigger: On Error
    if ($error = 0139)
       message "You must delete all invoices before deleting the customer"
       return -1
    else
       message $text($error)
       return -1
    endif

**Related Information**  

[On Error (Field)](OnError2.md "Location for handling field-level errors.")