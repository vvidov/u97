[📋 Table of Contents](../toc.md)

---

# Debugging in Character Mode

On a client running in character mode, the debug Proc statement causes a debug command line to be displayed at the bottom of the screen.

The debug command line has the following format:

{Trigger} Module:StatementNumber DebugInfo >

  * Triggerabbreviation of the trigger name, if applicable. See Trigger Name Abbreviations. If the next Proc statement is in global Proc, no trigger is displayed. 

  * Modulelabel of a Proc module. If no explicit module label is present, a module number is generated. See [Component Compilation](Component_compilation.md "The Proc compiler uses the compiled trigger object code to build a cross-reference table that is used to resolve references to labels. Labels in one trigger can be referenced by another, as can global Procs.").

  * StatementNumbernumber of the statement within the module.

  * DebugInfoeither the next Proc instruction, or the debugger's response to the previous command.

  * > Debug prompt. Enter debugger commands after this prompt.

For example:

  * {EXEC} Y1:1 > shows that the next instruction to be executed is the first statement executed in a component, where EXEC identifies the Execute trigger, Y1 the first module in the component, and 1 the first line in the module.

  * DO_TEST:7 > shows that the next instruction to be executed is the seventh line in the DO_TEST global Proc.

## Character Mode Debugger Commands

Many debugger commmands can be used in an abbreviated form. In the Syntax description of each command, the shortest form recognized is shown in capital letters. For example, SHow indicates that you can enter sh, sho, or show.

**Subtopics**

  * break  
Set or clear a break point
  * call  
Set or cancel breakpoints on call Proc statements
  * clrmess  
Declare how the message frame is cleared
  * done  
Return from the Proc module without executing further statements
  * dump  
Dump Proc instructions to the screen or message frame.
  * examine  
Display the contents of a field, function, or variable, or change the contents of variables or selected Proc functions.
  * filter  
Disable or enable debugging in a trigger.
  * frame  
Display the message frame
  * go  
Leave debug mode until the next breakpoint or debug statement.
  * help  
Display help for the debugger
  * ioprint  
Select the I/O messages sent to the message frame.
  * line  
Execute a number of Proc statements, without called modules.
  * message  
Display the text of a message
  * nop  
Skip the current statement without executing it
  * putmess  
Specify the destination of the message frame output
  * quit  
Exit the application immediately.
  * recall  
Redisplay the next Proc statement.
  * return  
Set or clear breakpoints on return and done Proc statements.
  * run  
Set or clear breakpoints on run statements
  * show  
Display breakpoint settings
  * step  
Execute a number of Proc statements
  * xtrace  
Start or stop the extended trace facility