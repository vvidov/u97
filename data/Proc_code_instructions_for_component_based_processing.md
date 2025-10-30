[📋 Table of Contents](../toc.md)

---

# Proc for Handling Components

Component-based development enables you to create multi-tier applications.

There are various Proc instructions and functions for handling component-based processing. Proc instructions can: 

  * Create new instances of components 

  * Delete instances of components 

  * Identify which instances of a component are attached to the current component instance 

  * Identify which instance of a component activated the current component instance 

  * Return the component type of any given component instance 

  * Send synchronous and asynchronous messages to an instance of a component 

  * Pass parameters to an instance of a component 

  * Activate operations in other components 

Unlike forms, which must be processed on the system where they are displayed, services, reports, and server pages can exist and be activated anywhere in the deployment infrastructure. 

Table 1. Proc for Component-Based Development Proc command |  Description  
---|---  
[newinstance](newinstance.md "Creates a new instance of a component.") |  Deletes an instance of a component.   
[activate](activate.md "Starts an operation on a specified component.") |  Starts an operation on a specified component.  
[deleteinstance](deleteinstance.md "Deletes an instance of a component.") |  Deletes an instance of a component.   
[$componentname](componentname.md "Return the name of the component from which the specified instance was created.") |  Return the name of the component from which the specified instance was created.   
[$componenttype](componenttype.md "Return the type of the specified component instance.") |  Return the type of the specified component instance.   
[$instancechildren](instancechildren.md "Return a list of instances attached to an instance.") |  Return a list of instances attached to an instance.  
[$instancedb](instancedb.md "Return an indication whether data in the current instance has been retrieved from a database.") |  Return an indication whether data in the current instance has been retrieved from a database.  
[$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.") |  Return the modification status of database fields in the current component instance.   
[$instancehandle](instancehandle.md "Return the handle of the requested instance.") |  Return the handle of the requested instance.   
[$instancemod](instancemod.md "Return the modification status of data in the current component instance.") |  Return the modification status of data in the current component instance.   
[$instancename](instancename.md "Return the name of the current component instance.") |  Return the name of the current component instance.   
[$instancechildren](instancechildren.md "Return a list of instances attached to an instance.") |  Return a list of instances attached to an instance.   
[$instanceparent](instanceparent.md "Return the name of the parent instance of the requested instance.") |  Return the name of the parent instance of the requested instance.   
  
**Subtopics**

  * [Effects of Proc Statements on Instance-Level Proc Functions](effectOfStatementsOnInstanceFunctions.md)  
The effect of Proc statements such as clear/e is determined by the relationships between component entities.

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")