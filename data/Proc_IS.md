[📋 Table of Contents](../toc.md)

---

# Proc

Proc is Uniface's procedural scripting language. It is used to define application behavior that is not available by default or cannot be captured in development object properties. 

Proc provides high-level statements, functions, expressions, and operators that enable you to efficiently manipulate data, and define application behavior. It is a powerful language that condenses complex processing into single commands. 

Most development objects have object-specific triggers in which you can define Proc modules that respond to specific events, or which can be called internally or exposed to other components. You can also define include Proc and global Proc which is reused in the code of other objects.

Proc is executed by the Uniface runtime engine when:

  * An event activates a trigger associated with an object.

  * An operation is activated by another operation or component.

  * An entry is called from elsewhere in the component.

For more information, see [Proc Modules](ProcModules.md "Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules.") and Programming in Uniface.

**Related Information**  

Triggers

Proc: Statements

[Proc: Functions](Proc_functions_IS.md)