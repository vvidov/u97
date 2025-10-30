[📋 Table of Contents](../toc.md)

---

# Menu (Entity)

Location for handling the processing that should occur after the structure editor function ^MENU is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| MNUE  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the component- or application-level Menu trigger may be activated.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The entity-level Menu trigger is activated by the structure editor function ^MENU (usually GOLD C), if the Menu trigger for the current field is empty. 

## Description

The Menu trigger is usually used to run a form with behavior Menu or to activate a menu bar. If Proc code is present in this trigger, the structure editor direction is set to Next. 

When a macro statement is executed in a menu form, the structure editor functions are executed on the normal form, then control returns to the menu form by way of the Menu trigger. 

Any Proc code in the entity-level Menu trigger overrides the component- and application-level Menu triggers. It is not possible to activate these triggers if the entity contains Proc code in its Menu trigger. 

**Related Information**  

Menu (Application)

[Menu (Component)](Menu2.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

Menu (Field)