[📋 Table of Contents](../toc.md)

---

# On Error (Field)

Location for handling field-level errors. 

Characteristic | Description  
---|---  
Trigger abbreviation| ERRF  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the standard error message for the error that activated the trigger is displayed.   
Return values|  If $status is less than zero, the user cannot leave the current field. The cursor remain in that field.   
  
## Trigger Activation

The On Error trigger is activated when a field-level error occurs. 

## Description

This trigger is activated whenever Uniface detects that one of a predefined set of errors has occurred. You can use this trigger to define what should happen when these errors occur. The error code that activated the On Error trigger is available in $error. Common errors are shown in the table. 

Table 1. Common error codes found in the field-level On Error trigger $error  |  Default message   
---|---  
0105  |  Not allowed to change primary key field.   
0119  |  Error on field _field_ ; illegal ValRep value.   
0120  |  Error on field _field_ ; subfield too large.   
0121  |  Error on field _field_ ; subfield too small.   
0122  |  Error on field _field_ ; incorrect checkdigit.   
0123  |  Error on field _field_ ; illegal format for numeric field.   
0124  |  Error on field _field_ ; illegal format for date field.   
0125  |  Error on field _field_ ; illegal format for time field.   
0126  |  Error on field _field_ ; illegal syntax format.   
0127  |  Error on field _field_ ; illegal entry format.   
0128  |  Error on field _field_ ; subfield too large to check.   
0129  |  Error on field _field_ ; subfield(s) are required.   
0130  |  Error on field _field_ ; too many subfields specified.   
0131  |  Error on field _field_ ; font not allowed.   
0133  |  Error on field _field_ ; ruler/frames not allowed.   
0134  |  Error on field _field_ ; italic not allowed.   
0135  |  Error on field _field_ ; underline not allowed.   
0136  |  Error on field _field_ ; bold not allowed.   
0137  |  Error on field _field_ ; open/close brackets do not match.   
0138  |  Error on field _field_ ; illegal format for floating field.   
0140  |  Validation failed for field _._  
0150  |  Requested number of "&" and "|" operators not supported.   
  
When the message appears, the actual field name is substituted for _field_. The default message is available in $text; for example: 

    $text("%%$error")

The processing associated with these error situations can be customized by adding Proc code to this trigger which checks the value of $error and acts accordingly. It is important to include an else block that handles all errors that you do not handle. By default, Uniface includes an else block, which is commented out so that the trigger still compiles. This else block is shown below: 

    ; Include an "else" block like the one shown below at the end of any
    ; Proc written in this trigger.
    ; ...
    ; else
    ;   message $text("%%$error")
    ;   return (-1)
    ; endif

## Web Applications

In Web applications, if the On Error trigger is empty, Uniface sets the default code to $fieldproperties(Field)="errormsg=$text(%%$error), but only if the trigger has been fired due to a validation error for a field or key. 

For more information on customizing this message, see $fieldproperties.

The following example shows how the On Error trigger can provide a more specific message for a situation: 

    ; trigger: On Error
    if ($error = 0105)
    message "You cant change the company number of an existing company!"
    return -1
    else
    message $text("%%$error")
    return -1
    endif

**Related Information**  

On Error (Entity)