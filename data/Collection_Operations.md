[📋 Table of Contents](../toc.md)

---

# Collection Operations

Location for defining entity-level Proc operations. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  ECOP  
Default Proc|  None  
Default action|  If no Proc code is present in the operations in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor. The ultimate effect depends on the component that invokes one of the operations present in this trigger.   
  
## Trigger Activation

The Collection Operations trigger is a container for operations and is never activated.

## Description

This trigger is used as a central repository for entity-level Proc operations; it is provided so that operations can be collected in a single location. Technically, this is not really a trigger, because there is neither a structure editor function nor a Proc statement that causes the activation of the trigger. Only the operations within the trigger are actually invoked. 

Before you can use operations in the Collection Operations trigger, you must first do the following:

  1. Specify the Collection Interface Name for the model entity. 

  2. Enter Proc code for your entity operations in the Collection Operations trigger for the model entity. 

  3. Compile the entity operation signatures for the entity. You can use the /ceo command line switch.

  4. Obtain the handles to the operations using the Proc function $collhandle and use the handles to invoke the operations. 

**Related Information**  

Operations

Occurrence Operations

Public and Partner Operations

Handles

Defining Modeled Entities

[$collhandle](collhandle.md "Return the handle of the specified entity.")