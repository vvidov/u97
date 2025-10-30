[📋 Table of Contents](../toc.md)

---

# Passing Handles as Variables and Parameters

The handle data type makes it possible to assign handles to parameters and variables (local, component, and global), as well as to non-database fields.

For example:

     variables
      handle vHandle  ![Reference to callout number 1](../images/zzCallout1.png)
    endvariables
    
    newinstance "testService", vHandle ![Reference to callout number 2](../images/zzCallout2.png)
    vHandle->runTest("test1") ![Reference to callout number 3](../images/zzCallout3.png)

![Callout number 1](../images/zzCallout1.png)|  Declare a variable of type handle.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create a new component instance and assign the returned handle to the variable.  
![Callout number 3](../images/zzCallout3.png)|  Activate the runtest operation on the referenced object.  
  
For more information, see [handle](DataTypeHandle.md "Uniface data type containing a single reference to a component instance, entity, occurrence, field, or OCX object.").

## Scope of a Handle Variable

A variable (or parameter) exists only as long as the trigger or operation in which it is declared is executing. When the trigger or operation ends, the variable (and the handle it contains) is deleted. If the variable was used in creating a new component instance, the component instance is also deleted. 

If this is undesirable, use a component variable rather than a local variable to hold the handle.

## Passing Handles Between Components

Handles can be passed between components as parameters to component, collection, and occurrence operations. 

To be available for activation by external components, operations must be public and available in the component signature. Operations are public by default, but only public component operations are automatically included in component signature. 

To include collection or occurrence operations in the component signature: 

  1. In the model, declare at least one public operation for the entity in the appropriate entity triggerCollection Operations or Occurrence Operations. For example:
         
         ;Collection Operations trigger of entity in model
         public operation setColor
         params
           string pColor : IN
         endparams
         ; do something
         return
         end

![Note icon](../images/note_icon.gif)Note: You need to include the entity in the model even if it is a non-database entity.

  2. Compile the entity operations. Choose Edit ► Compile Entity Operations.

## Public and Partner Handles

Like operations, handles can be modified as public or partner. Public handles can only access public operations; partner handles can access both public and partner operations. 

By default, a variable (or parameter) declaration with data type handle is public. 

The Proc functions $instancehandle, $occhandle, and $collhandle each return a partner handle. However, partner handles are implicitly converted to public handles once they are exposed to other components. Public handles cannot be converted to partner handles. 

**Related Information**  

[Activating Operations Using Handles](ActivatingOperationsUsingHandles.md "After obtaining the handle of an object, you can activate the object's exposed operations using the handle operator \(->\). The return value of an operation that has been activated using a handle is returned inline.")

Public and Partner Operations