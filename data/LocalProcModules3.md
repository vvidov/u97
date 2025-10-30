[📋 Table of Contents](../toc.md)

---

# Local Proc Modules, field level

Location for defining field-level Proc modules.

Characteristic | Description  
---|---  
Trigger abbreviation| LPMF  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The field-level Local Proc Modules trigger is a dummy trigger that is never activated. It provides a single location for local Proc modules used for the current field. 

## Description

This trigger is provided so that field-level local Proc modules can be collected into a single location. This makes a component that uses multiple local Proc modules easier to maintain. 

Technically, this is not a trigger because it is not activated by a structure editor function or a Proc statement. Only the Proc modules within the trigger are actually activated.

It is not a good idea to mix the levels of entry Proc modules. If, for example, you are defining field-level modules, place them in the Local Proc Modules trigger of the appropriate field, rather than in the Local Proc Modules trigger of the entity or component. 

![Note icon](../images/note_icon.gif)Note:  When an entity has been painted on a component, Proc modules that are defined in the Local Proc Modules triggers for all fields belonging to that entity are always available, regardless of whether that field has been painted on the component. However, Proc modules that are defined in other triggers of a field are available _only_ if that field has been painted or included in the field list for the entity. 

**Related Information**  

[call](call.md "Execute the specified entry or global Proc.")