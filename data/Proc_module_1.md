[📋 Table of Contents](../toc.md)

---

# Monitoring Proc Modules

The Uniface Debugger allows you to monitor and control the execution of Proc code. To select and monitor Proc modules, you can browse the component structure, view the call stack, and view the value of Proc expressions, and view the context of Proc errors.

The Debugger can monitor the following types of Proc module: 

Table 1. Proc module typesModule type description  
---  
Trigger  | Proc in a trigger, identified by the "Ynnn" label/number as shown in the Proc compile listing   
Operation  | Proc in an Operations trigger, identified by the name of the operation   
Global Proc  | Proc in a globally available library, identified by the global Proc name   
Global entry  | Proc within a global Proc module, identified by the name of the entry   
Local entry | Proc in a local entry (normally placed in Local Proc Modules triggers), identified by the name of the entry   
Menu | Proc in a menu item's Predisplay and Option triggers   
  
## Viewing Proc Information

Although the main window of the Uniface Debugger allows you to control and monitor Proc execution, you can also use the View menu to open other windows to provide additional information or different view of the information. 

Table 2. Uniface Debugger View MenuMenu Item | Description  
---|---  
Quick Watch | Enables you calculate the value of a valid Proc expression, add the expression to the Watches pane of the Debugger, or do both  
Select Watches | Enables you to select fields, variables, and Proc functions to add to the Watches pane.   
Browser | Opens the Browser, enabling you to navigate, select, and view Proc in the context of the component or object structure  
Call Stack | Displays the call stack, which is a list of the Proc modules that have activated or called another module, and their associated component names and line numbers.   
Error Context | Displays the contents of $procerrorcontext whenever a Proc error occurs ($procerror< 0). The Error Context window shows the context of only the latest Proc error.   
Message Log | Displays the Message Frame for the application being debugged.  
Settings | Enables you to select diagnostic settings and breakpoints.  
Preferences | Enables you to select startup, display, and close preferences, and to load and save Debugger state information.  
  
During debugging, the location of the current Proc instruction is displayed in the heading of the Module pane of the Debugger main window. This information: 

  * Structure type (Component, Library, or Menu), followed by the structure name. 

  * For a component, the entity name and field name ({EntityName{.FieldName}}), as applicable, followed by the short trigger name in brackets 

  * Proc module label (or name) and statement number, separated by a colon (:). These correspond to the labels and statement numbers shown in the compilation listing. 

**Subtopics**

  * [Browsing Proc Modules in the Uniface Debugger](Browse_the_contents_of_a_component_or_global_Proc.md)  
You can navigate to specific Proc modules in components or global Proc using the Browser and use it to set breakpoints and watches. 

**Related Information**  

[Proc Modules](ProcModules.md "Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules.")

[Browsing Proc Modules in the Uniface Debugger](Browse_the_contents_of_a_component_or_global_Proc.md "You can navigate to specific Proc modules in components or global Proc using the Browser and use it to set breakpoints and watches.")