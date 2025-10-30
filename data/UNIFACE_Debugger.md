[📋 Table of Contents](../toc.md)

---

# Uniface Debugger

The Uniface Debugger is a separate Uniface application that runs in parallel with the Uniface runtime system. Use the Debugger interactively to step through Proc code, trace I/O and Proc execution, browse Proc modules, set watches on expressions, and set breakpoints. 

You can view and influence the execution of Proc code and inspect or change data values to: 

  * Locate logical programming bugs 

  * Investigate application behavior and follow invocations 

  * Optimize a component by locating inefficient or inappropriate code 

Uniface provides two program group shortcuts for starting the Debuggerthe Client Debugger, which starts a local Debugger, and the Server Debugger, which attaches the Debugger to the to the Uniface Application Web Server( via the web server). This can be used to test static and dynamic server pages. 

## Server Debugger

The Server Debugger starts the Debugger with an additional flag: /deb=localhost+PortNumber:create. When you subsequently start a USP or DSP with the debug URL, the web server invokes it via the Uniface Router with the UST debug. This starts a Uniface Server with the extra flag: /deb=localhost+PortNumber:wait.

Whether you first start the server page, or first start the Server Debugger doesnt matter; as soon as they are both running, the Debugger appears, with the execute trigger code of the server page. 

**Subtopics**

  * [Starting the Uniface Debugger](Starting_the_UNIFACE_Debugger.md)  
You can start a debugging session with the Uniface Debugger in several ways.
  * [Debugger State](Debugger_state.md)  
The state of the Debugger consists of current settings, watches, and breakpoints. The current state can be saved as a named configuration for repeated use.
  * [Execution Control](Execution_control.md)  
Debugger execution control commands allow the application to run through irrelevant parts of the Proc code (under varying degrees of control), and afterwards return control to the Debugger.
  * [Monitoring Proc Modules](Proc_module_1.md)  
The Uniface Debugger allows you to monitor and control the execution of Proc code. To select and monitor Proc modules, you can browse the component structure, view the call stack, and view the value of Proc expressions, and view the context of Proc errors.
  * [Breakpoints](Breakpoints.md)  
A breakpoint is a marked code line, trigger, error, or condition that forces the application or component to break and the Debugger to take control of execution. 
  * [Watches](Debugger_watches.md)  
Watches are designated fields, variables, expressions, and functions that are continuously monitored while the application or component is debugged.
  * [Remote Debugging over TCP](Debugging_an_application_remotely_using_the_Debugger.md)  
You can debug any Uniface application (both client and server) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP. 

**Related Information**  

[Debugging Uniface Applications](Debugging1.md "Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.")

[Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")

[Debugging in Character Mode](DebuggingInCharacterMode.md "On a client running in character mode, the debug Proc statement causes a debug command line to be displayed at the bottom of the screen.")

[/deb](deb.md "Specify Uniface Debugger options.")

Uniface Web Application Server