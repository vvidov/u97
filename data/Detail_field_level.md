[📋 Table of Contents](../toc.md)

---

# Detail (Field) 

Location for reacting to ^DETAIL structure editor function, field level. 

Characteristic | Description  
---|---  
Trigger abbreviation| DTLF  
Default Proc| udefault.xml  
Default action|  If no code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Detail trigger is activated by the structure editor function ^DETAIL when this is the current field. 

## Description

This trigger is often used to activate an operation in the same or another component, to perform calculations, or to spawn another process. Data can be passed between components and processes using the activate statement, global or general variables. You cannot use local or component variables to pass data between components. 

The sequence of processing initiated by ^DETAIL starts at field level; if there is no Proc code in the field-level Detail trigger, Uniface activates the entity-level Detail trigger. If the field-level Detail trigger contains Proc code, Uniface does not activate the Detail trigger at entity-level. 

The structure editor is always placed in Next mode when the ^DETAIL function is used. 

If you want to carry out the same processing in the Detail trigger from all the fields in the entity, you should place the Proc code to do this in the entity-level Detail trigger, and leave the field-level Detail triggers empty. 

When activating another form component from a Detail trigger, it is normal to place Proc code in the Accept, Execute (or Operations), and Quit triggers of the activated form. See the Accept trigger for an example of this sort of coordinated code. 

The Proc code in this trigger does not have to activate another component. It is quite normal to place Proc code here that computes values or spawns another process to the operating system (although activating operating system services using instructions such as call, filebox, perform, and file manipulation Proc is a more elegant method than using the spawn Proc statement). 

In DSPs, the trigger can be executed on the client if it is implemented with the webtrigger and javascript instructions. In this case, the trigger is assumed to contain only JavaScript code, except for an optional scope block. For more information, see [Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.").

**Related Information**  

[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.")

[Detail (Entity)](Detail_entity_level.md "Location for reacting to ^DETAIL structure editor function, entity level.")

Execute

Operations

Quit