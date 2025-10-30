[📋 Table of Contents](../toc.md)

---

# Uniface Debugger

The Uniface Debugger is a separate Uniface application that runs in parallel with the Uniface runtime system. Use the Debugger interactively to step through Proc code, trace I/O and Proc execution, browse Proc modules, set watches on expressions, and set breakpoints. 

You can view and influence the execution of Proc code and inspect or change data values to: 

  * Locate logical programming bugs 

  * Investigate application behavior and follow invocations 

  * Optimize a component by locating inefficient or inappropriate code 

Table 1. Debugger icons Icon  |  Name  |  Meaning   
---|---|---  
![Icon for Debugger Go command](../images/start.gif) |  Go  |  Switches control to the application, allowing it to run until control is returned to the Debugger.  
![Icon for Debugger Step Into command](../images/stepinto.gif) |  Step Into  |  The current Proc statement is executed, then execution control is returned to the Debugger.   
![Icon for Debugger command "Step over"](../images/stepover.gif) |  Step Over  |  Steps over invocation Proc statements (call, activate, or run), then returns control to the Debugger after the invocation. This behavior also applies to the implicit calls of the read statement.   
![Icon for Debugger Step out command](../images/stepout.gif) | Step Out  |  Directs the Debugger to run until the return of the current Proc module. The return is the actual end of the module, even if there is not an explicit return statement. If another breakpoint or debug statement occurs before the return, the application breaks there first.  
![Icon for Debugger Quick Watch command](../images/qwatch.gif) |  Quick Watch  |  Opens the Quick Watch window   
![Icon for Debugger command "Toggle breakpointt"](../images/toggle1.gif) |  Toggle Breakpoint  |  Sets a breakpoint _on_ or _off_  
![Icon representing a Breakpoint](../images/tagstd.gif) |  Breakpoint  |  Indicates that a breakpoint is set for the line   
![Icon indicating the current Proc statement](../images/debptr.gif) |  Current line  |  Indicates the current Proc statement   
![Icon indicating a breakpoint](../images/tagptr.gif) |  Current Break  |  Indicates that the current Proc statement is a breakpoint   
![Icon for a Proc module](../images/entry.gif) |  Module  |  Represents a Proc module   
![Icon for a set of variables](../images/comcol.gif) |  Variables  |  Represents a set of variables   
![Icon for a variable](../images/gobgva.gif) |  Variable  |  Represents one variable   
![Icon for a field](../images/gobpar.gif) |  Field  |  Represents a field   
![Icon for an operation](../images/oper.gif) |  Operation  |  Represents an operation   
  
## Debugger Main Window

The main window of the Uniface Debugger consists of the following areas: 

Table 2. Areas of the Uniface Debugger main window Area  |  Description   
---|---  
Module pane  |  Displays the lines of Proc code of the executing Proc module. The heading of the pane contains the location of the current Proc module. A blue arrow in the left margin of the body of the pane points to the current Proc statement.   
Watches pane  |  Displays the current values for $status and $procerror, as well as the values of fields, variables, expressions, and Proc functions that you have selected to watch using the Quick Watch form or the Select Watches form. The Watches pane updates the display of these values each time execution control is passed to the Debugger. By clicking the Menu mouse button, you can remove a watch, edit the value, or copy the name of the watched item to the clipboard. You can save the list of watched items for a future Debugger session by using the Debugger Preferences form.   
Locals pane  |  Automatically displays the name and value of all operation and entry parameters, and of any active local variables, within the scope of the current Proc module.   
Icons toolbar  |  Contains icons for execution control , for displaying the Quick Watch form, and for toggling breakpoints.   
Menu items  |  Allows access to the other forms of the Debugger (including Settings and Preferences ), for execution control , and for controlling breakpoints (toggling and editing).   
  
![Note icon](../images/note_icon.gif)Note:  The Debugger is a left-to-right application only. If you attempt to run it in right-to-left mode (with a setting in your .asn file for $RTL_APPLICATION), the Debugger windows will not display correctly. 

## How to

  * [Starting the Uniface Debugger](Starting_the_UNIFACE_Debugger.md "You can start a debugging session with the Uniface Debugger in several ways.")

  * Maintain execution control within the active Proc module. See [Execution Control](Execution_control.md "Debugger execution control commands allow the application to run through irrelevant parts of the Proc code \(under varying degrees of control\), and afterwards return control to the Debugger.").

  * Toggle (set and reset) breakpoints at specific places in your Proc modules. See [Breakpoints](Breakpoints.md "A breakpoint is a marked code line, trigger, error, or condition that forces the application or component to break and the Debugger to take control of execution.") and [Working with Breakpoints](Set_and_edit_breakpoints.md "You can set breakpoints on Proc instructions, triggers, errors, or conditions.").

  * Watch the values of fields, variables, Proc functions, and expressions. See [Watches](Debugger_watches.md "Watches are designated fields, variables, expressions, and functions that are continuously monitored while the application or component is debugged.") and Working with Watches. 

  * Inspect the current call stack of Proc modules, that is, the stack (most recent on top) of calls to, or activates of, other modules. See [Monitoring Proc Modules](Proc_module_1.md "The Uniface Debugger allows you to monitor and control the execution of Proc code. To select and monitor Proc modules, you can browse the component structure, view the call stack, and view the value of Proc expressions, and view the context of Proc errors."). 

  * Modify the values of fields, variables, and watches. See [Changing the Value of a Field, Variable, or Watch](Change_the_value_of_a_field_variable_or_watch.md)

  * Browse the contents of Proc modules in components and libraries. See [Browsing Proc Modules in the Uniface Debugger](Browse_the_contents_of_a_component_or_global_Proc.md "You can navigate to specific Proc modules in components or global Proc using the Browser and use it to set breakpoints and watches.").

  * Display the error context of the most recent $procerror

  * Display the contents of the applications message frame 

  * Set and save Debugger diagnostic settings and preferences. See [Debugger State](Debugger_state.md "The state of the Debugger consists of current settings, watches, and breakpoints. The current state can be saved as a named configuration for repeated use.") and [Configuring the Uniface Debugger](ConfiguringTheDebugger.md "You can configure the Uniface Debugger by setting breakpoints and watches, and selecting preferences and settings from the View menu. The Uniface Debugger settings, watches, and breakpoints make up its state, which can be saved to the configuration file for repeated use."). You can:

    * Set the level of I/O messages to be dumped (see the $ioprint Proc function and the /pri command line switch) 

    * Set the level of tracing on validation checks, triggers, Proc errors (transient and persistent), and activate errors; you can also toggle full Proc tracing. 

    * Enable or disable any Uniface trigger, and set breakpoints on any (enabled) trigger 

    * Break on specific Uniface Proc errors 

    * Enable or disable the clrmess Proc statement (which is disabled by default in the Debugger), and send messages to the message frame or to the Transcript Window 

**Subtopics**

  * Quick Watch  
Calculate the value of a valid Proc expression, add the expression to the Watches pane of the Debugger, or do both. 
  * [Browser](UDBGBRWS.md)  
View the tree structure and the Proc modules in the current component, or in another component, or in a library. You can also toggle Breakpoints on and off in a Proc module, watch fields and variables, and change their values. 
  * Open Structure  
Select a structure (a component or global Proc) to be opened for the Browser window. The Open Structure form is accessible only via the open icon in the Browsers toolbar. 
  * [Edit Breakpoints](UDBGBR30.md)  
Add, remove, or edit multiple breakpoints at specific locations in your Proc modules. 
  * [Call Stack](UDBGCALL.md)  
The call stack is a list of the Proc modules that have activated or called another module, and their associated component names and line numbers. The most recent module appears at the top of the list. 
  * Error Context  
Displays the contents of $procerrorcontext whenever a Proc error occurs ($procerror< 0). 
  * Message Frame  
Displays the messages for the application or component. 
  * [Edit Field, Variable, or Watch](UDBGED30.md)  
Change the value of a field, variable, or watch expression. 
  * Settings  
Specify diagnostic settings for the current Debugger session.
  * Settings: I/O Print  
Choose the level of I/O messages that are displayed in the message frame or transcript window.
  * Settings: Tracing  
Choose the level or type of Proc-related tracing to be displayed in the message frame or transcript window. 
  * Settings: Triggers  
Choose the triggers you want to be enabled or disabled for debugging, or those that you want to be set as breakpoints. 
  * Settings: Errors  
Set a specific Proc error value ($procerror) as a breakpoint. 
  * Settings: Message Frame  
Specify whether the clrmess Proc instruction is enabled or disabled, and whether application messages are sent to the application's message frame or to the application's transcript window. 
  * Debugger Preferences  
Specify general preferences for the Debugger and save and load state settings in the configuration file. 
  * Select Watches  
Select fields, variables, and Proc functions to add to the Watches pane. 

**Related Information**  

[Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")

[Remote Debugging over TCP](Debugging_an_application_remotely_using_the_Debugger.md "You can debug any Uniface application \(both client and server\) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP.")