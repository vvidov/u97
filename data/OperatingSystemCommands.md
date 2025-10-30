[📋 Table of Contents](../toc.md)

---

# Operating System Commands

Uniface enables you to pass commands to the operating system and catch the returned output using the COMMAND and COMMANDOUT operations.

These operations can be called from Proc using the activate statement with the operating system command as a parameter. The maximum length of a command depends on the operating system. 

Table 1. Maximum Command Length  Operatingy System  |  Maximum Length   
---|---  
Windows  |  8K   
Unix/Linux |  4K  
VMS |  256 bytes  
iSeries |  512 bytes  
  
If the command length exceeds the operating system limit, the command will fail.

If the operating system command is not valid, an activation error occurs, and $status and $procerror are set to -150.

Services are not interactive, so you cannot use an OS service to run an interactive application. Instead, use the spawn Proc statement to execute an application. 

By default, the OS service operations are run synchronously. To run asynchronously, you can use the /async switch in the activate statement. For example:

     activate/async "OS".command ("at -fm myscript")

**Subtopics**

  * [Implementing an OS Service](ImplementingAnOSComponent.md)  
Uniface enables you use an operating system service to send commands and return output from an operating system.

**Related Information**  

[Component Implementations](Component_implementations.md "A component implementation defines the technology used to deploy it. Each component can have one or more implementations, making it possible for users to choose the implementation they want to use when the application is deployed. The component signature defines the implementations a component has.")

[Implementing an OS Service](ImplementingAnOSComponent.md "Uniface enables you use an operating system service to send commands and return output from an operating system.")