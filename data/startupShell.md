[📋 Table of Contents](../toc.md)

---

# Startup Shells

A startup shell is an application module used to initialize and run an application (Windows or character-based) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app. 

Different types of startup shells support different sets of properties and triggers for coding application behavior, such as setting up the application environment, authenticating users, executing components, and performing cleanup operations. Uniface supports the following types of startup shell:

  * Windows application shelldefines the appearance and behavior of the application window in which form components, menus, and panels run.

  * Character mode application shelldefines the layout and behavior of a character mode application.

  * Server shelldefines the behavior of an application server. This can be used in place of the Uniface Server that is provided by default.

  * Mobile shelldefines the general and platform-specific properties required to generate an app for one or more mobile devices, such as phones and tablets that run on Android or iOS.

During compilation, these result in a runtime startup shell with the file extension .aps. For example, the Uniface Development Environment and Uniface Debugger are both Windows applications (respectively, ide.aps and udbg.aps), and the Uniface Server is started using a server shell called userver.aps. Startup shells for mobile apps are used only during development. The .aps file is not executed.

**Subtopics**

  * [Startup Shells for Client/Server Applications](apsForApplications.md)  
An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.
  * [Startup Shells for Application Servers](apsForServers.md)  
A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services. 
  * [Startup Shells for Mobile Apps](appShellForMobile.md)  
When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets. 
  * [Startup Shell Triggers](apsTriggers.md)  
All startup shells share a common set of triggers that can be used to code the behavior of the application or server when it starts, activates a component operation, or receives a message. 
  * [Define a Startup Shell](definingStartupShells.md)  
A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.
  * [Executing Applications](Run_your_applications.md)  
You can execute the application using uniface.exe or make a copy of uniface.exe with your application name.

**Related Information**  

[Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")

[Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.")

[Startup Shells for Mobile Apps](appShellForMobile.md "When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets.")

[Define a Startup Shell](definingStartupShells.md "A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.")