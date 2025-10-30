[📋 Table of Contents](../toc.md)

---

# Operations

Operations are Proc modules that are defined using the operation Proc statement. In addition, the Execute, Accept, and Quit triggers of a component are treated as the default operations of a component.

Operations are analogous to methods in other programming languages; they perform specific actions and can be activated by other operations. They can exchange information via input and output parameters. 

Operations can be declared as public, in which case they can be can invoked from other components, or partner, in which case they can only be invoked from within a component. Partner operations are only visible for partners inside the same component. They have a name scope, so partner operations with the same name can be defined in different operations Proc containers. 

Operations can also be called by other components if you make their signature available. A Uniface signature is a component interface description. It defines the component name, its operations and their sequence, and the parameters for each operation, including their data type and direction. The interface shields the actual implementation of the components, allowing components of different origin to communicate through their respective interfaces. 

**Related Information**  

Public and Partner Operations

Proc: Predefined Operations

operation

[Exec](exec.md "Defines the component behavior when the component is activated.")

[Accept](accept.md "Define the behavior that should occur during an Accept request.")

Quit