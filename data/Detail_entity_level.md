[📋 Table of Contents](../toc.md)

---

# Detail (Entity)

Location for reacting to ^DETAIL structure editor function, entity level. 

Characteristic | Description  
---|---  
Trigger abbreviation| DTLE  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Detail trigger is activated by the structure editor function ^DETAIL when the field-level Detail trigger is empty or when there is no current field. 

## Description

This trigger is often used to activate an operation in the same or another component, to perform calculations, or to spawn another process. Data can be passed between components and processes using the activate statement, global or general variables. 

The sequence of processing initiated by ^DETAIL starts at field level; if there is no Proc code in the field-level Detail trigger, Uniface activates the entity-level Detail trigger. Use the entity-level Detail trigger either for Proc code that is applicable for all painted fields in the entity or as a default action that can be overridden for specific fields in the field-level Detail trigger. 

As usual when processing structure editor functions, all outstanding syntax and data validation checks for the modified part of the active path are carried out before activating the trigger associated with the structure editor function. In the case of Detail, this means that Uniface does not activate the Detail trigger if any of these checks fails. 

If Proc code is present in this trigger, the structure editor direction is always set to Next. 

You can define the default Proc code for an entity in the model definition of the entity. This causes the Proc code in the model definition of the entity to be copied into the entity's definition whenever it is painted in a form. This is quicker than defining the Proc code every time the entity is painted. You can define a form variation for a painted entity by changing the copied Proc code. 

**Related Information**  

[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.")

Detail (Field)

Execute

Operations

Quit