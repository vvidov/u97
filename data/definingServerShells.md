[📋 Table of Contents](../toc.md)

---

# Define an Application Server Shell

Create a an application server shell when you want to define customized behavior for a Uniface server. 

  1. Choose Editors ► Startup Shell and enter a name for the new shell. 

The shell editor (Define Startup Shell Properties) is displayed.

  2. In the Shell Type property, choose Server.

The editor displays a tab for More properties, in which you can specify user-defined properties. 

  3. If you have defined global objects such messages and global Procs, click >> beside Library and select the application library containing these objects.

  4. Click Triggers to display the Trigger Editor. 

  5. Write Proc code in the Application Execute to define the application environment, and other behavior required to initialize the application. 

For example, you can set the language and library, or open a database that requires explicit logon information. For more information, see [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.").

  6. Optionally, write code in other triggers to respond to user requests and messages from other components.

For example, for a web application server, you could use the Pre Request trigger to authenticate the user before activating specific components or operations.

     * [Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")
     * Pre Request
     * Post Request
  7. Compile the startup shell. Choose File ► Compile.. 

**Related Information**  

[Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.")