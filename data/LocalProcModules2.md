[📋 Table of Contents](../toc.md)

---

# Local Proc Modules, entity level

Location for defining entity-level Proc modules.

Characteristic | Description  
---|---  
Trigger abbreviation| LPME  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The effect of a return value depends on the Proc module that called one of the modules present in this trigger.   
  
## Trigger Activation

The entity-level Local Proc Modules trigger is a dummy trigger that is never activated. It provides a single location for local Proc modules used for the current entity. 

## Description

This trigger is provided so that entity-level local Proc modules can be collected into a single location. This makes a component that uses multiple local Proc modules easier to maintain. 

Technically, this is not a trigger because it is not activated by a structure editor function or a Proc statement. Only the Proc modules within the trigger are actually activated.

It is not a good idea to mix the levels of entry Proc modules. If, for example, you are defining entity-level modules, place them in the Local Proc Modules trigger of the appropriate entity, rather than in the Local Proc Modules trigger of the component or a field. 

**Related Information**  

[call](call.md "Execute the specified entry or global Proc.")