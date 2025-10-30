[📋 Table of Contents](../toc.md)

---

# Access Points

An access point is a component in a subsystem that has a public interface, making the component accessible from other subsystems. 

Components that have a private interface are accessible only within their subsystem. 

Access points enable you to make a clear distinction between the contents of different subsystems. The component icon indicates its status as an access point. 

However, this behavior is a filter onlyif required, you can force a link to a component that is not an access point in another subsystem by entering the appropriate activate statement in the source component. 

**Subtopics**

  * Subsystems  
Subsystems are named groups of related components that are in the same repository. They enable you to create functional groups when you are modeling and integrating an application, which can be useful for authorization and source control. However, subsytems have no effect on distribution or deployment. 
  * Modeled Components  
A modeled component is one for which a signature exists, but for which no implementations have been specified. Therefore, only the specification details for the component are known. These details include a definition of the component interface, a functional description of the interface, specification keywords, a description, and comments. 
  * Defining Subsystems  
Use the Component Integration Editor to define subsystems.
  * Defining Components in the Component Integration Editor  
You can model both Uniface and non-Uniface components in the Component Integration Editor. 
  * Moving Components Between Subsystems  

  * Compiling Components in a Subsystem  
In the Component Integration Editor you can compile several components in one subsystem, or components from several subsystems. This allows you to edit components at different stages and compile them in one step.