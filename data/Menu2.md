[📋 Table of Contents](../toc.md)

---

# Menu (Component)

Location for handling the processing that should occur after the structure editor function ^MENU is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| MNUS  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the application-level Menu trigger may be activated.   
Return values| The value of $status has no effect on the structure editor. A negative value causes the terminal to beep.  
  
## Trigger Activation

The component-level Menu trigger is activated by the structure editor function ^MENU (usually GOLD C), if the Menu triggers for the current field and entity are empty. 

## Description

The Menu trigger is usually used to run a form with behavior Menu or to activate a menu bar. If Proc code is present in this trigger, the structure editor direction is set to Next. 

When a macro statement is executed in a menu form, the structure editor functions are executed on the normal form, then control returns to the menu form by way of the Menu trigger. 

Any Proc code in the component-level Menu trigger overrides the application-level Menu trigger. It is not possible to activate the application-level trigger if the component contains Proc code in its Menu trigger. 

**Related Information**  

Menu (Application)

Menu (Entity)

Menu (Field)