[📋 Table of Contents](../toc.md)

---

# Menu (Application)

Location for handling the processing that should occur after the structure editor function ^MENU is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| MNUA  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor. A negative value causes the terminal to beep.  
  
## Trigger Activation

The application-level <Menu> trigger is activated by the structure editor function ^MENU (usually GOLD C), only if the field-level, entity-level, and component-level <Menu> triggers are empty. 

## Description

The <Menu> trigger is usually used to run a form with behavior Menu or to activate a menu bar. If Proc code is present in this trigger, the structure editor direction is set to Next. For more information, see macro. 

The following example runs the form OPTIONS when the user activates the Menu trigger with the ^MENU function. This example only works if the component-level, entity-level, and field-level Menu triggers are empty. 

    ; trigger: <Menu> (at the application level)
    run "OPTIONS"

**Related Information**  

[Menu (Component)](Menu2.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

[Menu (Entity)](Menu3.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

[Menu (Field)](Menu4.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")