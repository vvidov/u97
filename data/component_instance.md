[📋 Table of Contents](../toc.md)

---

# Component Instances

A component instance is a runtime version of a Uniface or non-Uniface component. It is possible to have multiple instances of the same component running simultaneously.

A new component instance is created when the newinstance statement is executed. Once the instance is created, it is possible to start operations using the activate statement, or by using handles. 

The newinstance statement may include a number of parameters that determine how the component instance is started. For example, whether a new form instance is modal or is displayed as a popup form .

A component instance is said to be attached to the calling component instance when it is created using the /attached switch with the newinstance command, or when its Modality & Attachment widget property is set to Non-Modal, Attached. Attached component instances are deleted when the calling component exits. 

Component instances are deleted by the deleteinstance statement. Component instances that were created using a handle can also be deleted by dropping the reference count to 0. For more information, see Reference Counting.

**Subtopics**

  * [Attached Component Instances](closingAttachedInstances.md)  
Uniface uses a two-phase close mechanism for attached component instances. 
  * [Component Memory Management](componentMemoryManagement.md)  
At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory. 

**Related Proc**  

[activate](activate.md "Starts an operation on a specified component.")

newinstance

deleteinstance

**Related Information**  

DSP Component Instances

Handles