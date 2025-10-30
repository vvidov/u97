[📋 Table of Contents](../toc.md)

---

# Proc Code and Memory 

When a component is compiled, any Proc code is compiled into a tokenized intermediate format. This intermediate format code is then interpreted by Uniface at run time. When a component is loaded, Uniface places the compiled Proc code into memory. This is then interpreted by Uniface, one statement at a time. 

![Note icon](../images/note_icon.gif)Note:  No single block of compiled Proc code may exceed 32 kilobytes. If the Proc code in a trigger compiles to more than 32 kilobytes of object code, split the Proc code into several entry modules. 

Component variables are stored in the component variable table; the amount of memory required depends on the number of component variables. Global variables require a fixed amount of storage, which is not released until the application is exited. This is because global variables are shared between several different components and are valid for more than the duration of a single component. 

![Note icon](../images/note_icon.gif)Note:  The maximum object size of a global Proc, including all its modules, is 2 gigabytes. The maximum size per individual module is 32 kilobytes. 

## Local Proc Modules

The tokenized Proc code of a component is organized as one contiguous block in memory. This means that linear Proc code (that is, Proc code with no call statements) is executed without any overhead. However, a call statement causes Uniface to branch to the called code. The branch address is stored as an offset within the contiguous block. This is illustrated in the figure: 

Figure 1. Tokenized Proc Code Calling Local Proc Module  
![Graphical content.](../images/organizationoftokenizedproccode.jpg)

Uniface stores a call address as an offset within the contiguous block of memory containing the tokenized Proc code. 

![Note icon](../images/note_icon.gif)Note:  It is recommended that you place local Proc modules in one of the Local Proc Modules triggers provided at component, entity, and field level. 

## Global Procs

Global Procs are loaded into memory as required. When a reference to a global Proc is first encountered by the Proc interpreter, the global Proc is loaded (from the DOL, UAR, or from UOBJ.TEXT) and stored in memory. The interpreter then binds this address to the call statement. This is shown in the figure: 

Figure 2. Tokenized Proc Module Callling Global Proc  
![Graphical content.](../images/procmodulethatcallsaglobalproc.jpg)

Because of the way global Procs are loaded on demand, the first time the global Proc is referenced by an application, there is an overhead while Uniface retrieves the global Proc and binds the address to that particular call statement. However, once the address of the global Proc has been bound, subsequent access to that global Proc from this particular call statement is much quicker. 

If this global Proc is called by another call statement, the address of the global Proc is bound to this instance of the call statement. There is a delay while Uniface finds the location of the global Proc. To minimize the overhead of rebinding several different calls to the same global Proc, it can be advisable to define a local entry routine to the global Proc and to access the global Proc only via this locally defined entry. 

![Note icon](../images/note_icon.gif)Note:  To improve performance, a global Proc is only loaded once. If you modify a global Proc during a Uniface application session, these modifications are not recognized until the application has been exited and restarted. 

If during component compilation, the compiler encounters a call to a global Proc which does not exist in either the component library, the application library, or SYSTEM_LIBRARY, the Proc compiler issues a warning message. 

## Global Procs and Global Variables

When compiling a global Proc which uses a global variable, the compiler first checks the library SYSTEM_LIBRARY for the presence of the variable. If the variable is not present there, the library defined for the application is checked; if it is not found there, the library defined in the component is checked. If the variable is not present in any of these libraries, the compiler issues a warning message. 

At run time, Uniface optimizes references to global variables. For example, consider a global variable $$REG that is defined in LIBA, LIBB, and in SYSTEM_LIBRARY. Component A is defined to use LIBA, while component B uses LIBB; both components use $$REG. If one of the components alters the value of $$REG, this change will be noted in the other component, since both components use $$REG of the SYSTEM_LIBRARY. 

**Related Information**  

[entry](entry.md "Label the start of a Proc entry")

[call](call.md "Execute the specified entry or global Proc.")