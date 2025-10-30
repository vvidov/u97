[📋 Table of Contents](../toc.md)

---

# Execution Control

Debugger execution control commands allow the application to run through irrelevant parts of the Proc code (under varying degrees of control), and afterwards return control to the Debugger.

The Debugger runs at the same time as the application that is being debugged. However, at any given moment, the execution of Proc code is under the control of either the Debugger or the application, not both. Even while an application is running under Debugger control, the application still reacts to actions of the user interface. 

## Debugger Focus and Control

At the beginning of a debugging session, the Debugger has control and focus. Control and focus switch to the application under the following circumstances: 

  * The application reaches an idle state, waiting for user action 

  * A nodebug Proc statement is encountered 

  * The Debug ► Go command is issued 

Control and focus switch from the application to the Debugger whenever: 

  * A breakpoint is reached 

  * A debug Proc statement is encountered. (When the nodebug statement is encountered, this is the only way the Debugger can regain control) 

  * The Debug ► Halt command is issued 

## Debugger Toolbar

The following icons are available in the Debugger toolbar for execution control, and correspond to several of the items in the Debug menu. 

Table 1. Toolbar icons used by the Debugger Icon  |  Command  |  Action   
---|---|---  
![Graphic: Icon for Debugger command "Go"](../images/start.gif) |  Go  |  Switches control to the application, allowing it to run until control is returned to the Debugger.   
![Graphic: Icon for Debugger command "Step Into"](../images/stepinto.gif) |  Step Into  |  The current Proc statement is executed, then control is returned to the Debugger.   
![Graphic: Icon for Debugger command "Step over"](../images/stepover.gif) |  Step Over  | Steps over invocation Proc statements (call, activate, or run), then returns control to the Debugger after the invocation. This behavior also applies to implicit calls of the read Proc statement.   
![Graphic: Icon for Debugger command "Step out"](../images/stepout.gif) |  Step Out  |  Directs the application to run until the return of the current Proc module. The return is the actual end of the module, even if there is not an explicit return statement. If another breakpoint or debug statement occurs before the return, the application breaks there first.   
  
## Debug Menu

Most menu items in the Debug correspond to the icons in the Debugger toolbar. However, the menu also contains items for breakpoint and execution control. 

  * Run to Cursorpasses control to the application until the selected Proc statement is reached; it acts as a temporary breakpoint. Highlight the line of code in the Module pane that you want to act as the temporary breakpoint, then choose  Debug  ► Run to Cursor . The application runs until it reaches the highlighted line of code, that becomes the new current Proc statement. 

  * Skipcauses the current Proc statement to be skipped. It is not possible to skip the done Proc statement at the end of a module. 

  * Haltforces a running application to break immediately, returning control to the Debugger. 

When the application has control, the Go, Step Into, Step Over, Step Out, Run to Cursor, and Skip menu items are dimmed. When the Debugger has control, the Halt menu item is dimmed. 

**Related Information**  

[Breakpoints](Breakpoints.md "A breakpoint is a marked code line, trigger, error, or condition that forces the application or component to break and the Debugger to take control of execution.")

Monitoring Proc Modules