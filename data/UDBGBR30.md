[📋 Table of Contents](../toc.md)

---

# Edit Breakpoints

Add, remove, or edit multiple breakpoints at specific locations in your Proc modules. 

You can also specify conditional breakpoints, which means that the application should break only if a certain condition occurs. 

## Buttons

  * Removeremove the breakpoint highlighted in the Location list. 

  * Addadd a new breakpoint as specified in the Details fields. 

  * OKaccept the modifications you have made using this form

  * Cancelexit this form without applying the changes. 

## Fields

  * Location list

  * Structure

  * [Type](Type_Edit_breakpoints.md "For a new breakpoint, select a component or global Proc from the drop-down list.")

  * Module

  * Line

  * Condition

## How to

[Working with Breakpoints](Set_and_edit_breakpoints.md "You can set breakpoints on Proc instructions, triggers, errors, or conditions.")

**Subtopics**

  * Location list  
Displays the structure name, Proc module name, and line number of existing breakpoints. 
  * Structure  
Name of the component or global Proc containing the breakpoint
  * Module  
Name of the Proc module
  * Line  
Proc module line number where the breakpoint is located
  * [Type](Type_Edit_breakpoints.md)  
For a new breakpoint, select a component or global Proc from the drop-down list. 
  * Condition  
Conditional expression that can be handled by the $condition Proc function. 

**Related Information**  

[Breakpoints](Breakpoints.md "A breakpoint is a marked code line, trigger, error, or condition that forces the application or component to break and the Debugger to take control of execution.")