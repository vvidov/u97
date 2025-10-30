[📋 Table of Contents](../toc.md)

---

# Switch Keyboard

Trigger for handling the processing for loading a new keyboard translation table. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  SWIT  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Switch Keyboard trigger is activated by the structure editor function ^SWITCH_KEY. 

## Description

The Switch Keyboard trigger defines the application-wide actions that should be taken when the user activates the trigger with the ^SWITCH_KEY structure editor function. This trigger is generally used to load a new keyboard translation table (using the $keyboard function), for example to change from the default mode to numeric keypad mode. This is shown in the following example: 

     ; trigger: Switch Keyboard
    if ($keyboard = 'vtnum')
    $keyboard = "VT200"
    message "Default keyboard in use."
    else
    $keyboard = "VTNUM"
    message "Numeric keyboard in use."
    endif

Often, this trigger contains the debug statement, although this statement should only appear in development applications, not production ones. 

If it is necessary to define actions that should only apply to particular forms, the Proc code in the <Switch Keyboard> trigger can include tests on $instancename. Be aware that this can make maintenance more difficult, especially when a form that is explicitly mentioned in a test is replaced by a form with a different name.