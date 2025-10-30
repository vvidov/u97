[📋 Table of Contents](../toc.md)

---

# Call Stack

The call stack is a list of the Proc modules that have activated or called another module, and their associated component names and line numbers. The most recent module appears at the top of the list. 

At run time, each call to a Proc module is added to the Proc call stack. When a module is called recursively, a level of Proc nesting is added to the call stack. If the nesting level reaches 500, Uniface issues a fatal error message (9033 "Runtime error: Proc stack overflow").

## Call Stack Fields

  * Componentname of the component in which the calling Proc module is located.

  * Modulename of the calling Proc module. 

  * Lineline number of the call or activate Proc statement. 

## How to

To view the call stack, choose View ► Call Stack from the Debugger menu.

**Subtopics**

  * Component  
Displays the component name associated with the Proc module in the adjacent Module field. 
  * Module  
Displays the name of the Proc module that has activated or called another module. 
  * Line  
Displays the line number of the Proc statement for the module that has called or activated another module. 

**Related Information**  

[Monitoring Proc Modules](Proc_module_1.md "The Uniface Debugger allows you to monitor and control the execution of Proc code. To select and monitor Proc modules, you can browse the component structure, view the call stack, and view the value of Proc expressions, and view the context of Proc errors.")