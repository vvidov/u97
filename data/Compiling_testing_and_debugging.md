[📋 Table of Contents](../toc.md)

---

# Testing and Debugging

Uniface enables you to test and debug individual components or entire applications. 

You can compile and test individual components from within the Uniface Development Environment, or run applications independently to test the application as a whole. 

Tools and functionality such as the Uniface Debugger and various Proc instructions can help you investigate application behavior, optimize components, locate programming bugs, and influence application execution. Uniface profiling functionality enables you to further analyze performance problems.

![Note icon](../images/note_icon.gif)Note: For information on testing and debugging server pages, see Debugging in a Web Environment and Configuring the Web Test Environment

**Subtopics**

  * Testing Desktop Application Components  

  * Debugging Uniface Applications  
Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.
  * Uniface Debugger  
The Uniface Debugger is a separate Uniface application that runs in parallel with the Uniface runtime system. Use the Debugger interactively to step through Proc code, trace I/O and Proc execution, browse Proc modules, set watches on expressions, and set breakpoints. 
  * Debugging in Character Mode  
On a client running in character mode, the debug Proc statement causes a debug command line to be displayed at the bottom of the screen.
  * Messages and Log Files  
All Uniface applications can be configured to create log files that document actions and events, as well as warning and error messages. You can use Proc instructions to generate messages and assignment settings to generate log files. You can also control the type of events that are logged. 
  * Proc Profiling and Tracing  
Proc profiling enables you to analyze performance problems by logging trigger processing time. Proc tracing enables you to log the Proc code that was executed, optionally enhanced with additional information. 

**Related Information**  

Debugging in a Web Environment

Testing and Debugging Applications on Windows CE