[📋 Table of Contents](../toc.md)

---

# Subsystems

Subsystems are named groups of related components that are in the same repository. They enable you to create functional groups when you are modeling and integrating an application, which can be useful for authorization and source control. However, subsytems have no effect on distribution or deployment. 

Uniface creates a default subsystem (called Default) at startup, which cannot be deleted. It contains all components that do not belong to a user-defined subsystem. 

A component can only be located in one subsystem, but it can be moved from one subsystem to another.

Subsystems cannot be nested. 

You can define subsystems in the Component Integration Editor.