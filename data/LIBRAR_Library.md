[📋 Table of Contents](../toc.md)

---

# Library

Specifies the library containing the global objects used by the component or startup shell. If no library is specified, the library defined for the application startup shell is used. Otherwise, SYSTEM_LIBRARY is used as the default. 

Expected Value: |  String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
## Usage

Dynamic? |  No  
---|---  
Dependencies: |  None  
  
## Applies To

  * All component types. For more information, see [Components](components_IS.md "Application components are self-contained, interchangeable software modules that handle application processing. They are technology-independent, so compiled components can be run on any operating system.").
  * Application startup shells. For more information, see [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.").
  * Server startup shells. For more information, see [Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.").

**Related Information**  

[Libraries](libraries.md "Libraries are named collections of objects. Most of the objects that a library contains are globally accessible at runtime and are therefore known as global objects. However, a library can also contain include Proc, which are fragments of Proc code that can be injected into Proc during compilation.")