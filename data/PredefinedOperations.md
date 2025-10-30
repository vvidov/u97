[📋 Table of Contents](../toc.md)

---

# Proc: Predefined Operations

Predefined operations consist of selected component triggers, which are treated as the component's default operations, and reserved operation names that can be explicitly implemented in the Operations trigger of a component. 

**Subtopics**

  * [Accept](accept.md)  
Define the behavior that should occur during an Accept request.
  * [Attach](attach_1.md)  
Defines the component behavior for a contained DSP instance after it is attached to a parent DSP.
  * [Cleanup](cleanup.md)  
Defines the component behavior when a component instance is removed.
  * [Detach](detach.md)  
Defines the component behavior when a contained DSP component instance is detached from the parent DSP.
  * [Exec](exec.md)  
Defines the component behavior when the component is activated.
  * [Init](init.md)  
Defines the component behavior when a component instance is created with newinstance (or by activate when newinstance is executed implicitly). 
  * Quit  
Defines the processing that should occur during a Quit request. 

**Related triggers**  

[Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.")

[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.")

Quit