[📋 Table of Contents](../toc.md)

---

# Menu (Field)

Location for handling the processing that should occur after the structure editor function ^MENU is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| MNUF  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the Menu trigger for the current entity, component, or application may be activated.   
Return values| The value of $status has no effect on the structure editor. A negative value causes the terminal to beep.  
  
## Trigger Activation

The field-level Menu trigger is activated by the structure editor function ^MENU (usually GOLD C) when the cursor is in the current field. 

## Description

The Menu trigger is usually used to run a form with behavior Menu or to activate a menu bar. If Proc code is present in this trigger, the structure editor direction is set to Next. 

When a macro statement is executed in a form with behavior Menu, the structure editor functions are executed on the form with behavior Normal; control then returns to the form with behavior Menu by way of the Menu trigger.

Any Proc code in the field-level Menu trigger overrides the entity-, component-, and application-level Menu triggers. It is not possible to activate these triggers if the current field contains Proc code in its Menu trigger. 

**Related Information**  

Menu (Application)

[Menu (Component)](Menu2.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

[Menu (Entity)](Menu3.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")