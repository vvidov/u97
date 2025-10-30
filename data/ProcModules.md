[📋 Table of Contents](../toc.md)

---

# Proc Modules

Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules. 

The following types of Proc module are available:

  * OperationsProc that can be executed by other modules, or by external applications if it has a signature. Operations are defined using the operation Proc statement. They can only be defined in the Operations trigger of a component, and in the Collection Operations and the Occurrence Operations triggers of an entity.

  * Predefined operationsselected component triggers, such as Accept and Execute, and reserved operation names, such as init and cleanup.

  * EntriesProc that can only be executed within the scope of the object for which it is defined. Thus, local entries can be defined for a field or component, and global entries can be defined for a library, making them available throughout the application. Entries are defined using the entry Proc statement and can be executed using the call statement.

**Subtopics**

  * [Operations](operations.md)  
Operations are Proc modules that are defined using the operation Proc statement. In addition, the Execute, Accept, and Quit triggers of a component are treated as the default operations of a component.
  * Public and Partner Operations  
Operations can be modified using the public or partner modifier. These determine whether an operation can be invoked from other components or only used internally.
  * [Global Proc](GlobalProcScript.md)  
Global Proc modules provide common functionality that can be invoked from any application component at runtime. 
  * [Include Proc](IncludeScript.md)  
Include Procs are named fragments of Proc that are copied into other Proc during compilation, at the point where they are referenced. 
  * [Proc Call Stack](procCallStack.md)  
When Proc modules are called or activated at runtime, the call is added to the Proc call stack. You can view the call stack using the Uniface Debugger. 

**Related Proc**  

[operation](operation.md "Define an operation that will be executed on the server.")

[entry](entry.md "Label the start of a Proc entry")

[call](call.md "Execute the specified entry or global Proc.")

**Related triggers**  

[Operations](Operations.md "Location for defining component operations.")

[Collection Operations](Collection_Operations.md "Location for defining entity-level Proc operations.")

[Occurrence Operations](Occurrence_Operations.md "Location for defining entity occurrence operations.")

[Local Proc Modules, component level](LocalProcModules.md "Location for defining component-level Proc modules.")

[Local Proc Modules, entity level](LocalProcModules2.md "Location for defining entity-level Proc modules.")

[Local Proc Modules, field level](LocalProcModules3.md "Location for defining field-level Proc modules.")

**Related Information**  

Proc Modules in Triggers