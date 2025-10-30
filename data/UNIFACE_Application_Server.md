[📋 Table of Contents](../toc.md)

---

# Uniface Server

The Uniface Server is a server-based process that enables Uniface clients to access remote resources or execute remote components. It can act as a data server, a file server, or an application server, and also provides web application support. 

The Uniface Server provides the following functionality:

  * Remote data accessaccesses application data, and reads and writes server-based application files 

  * Uniface Virtual Machineexecutes remote Uniface components (services and reports) 

  * Remote application invocationexecutes other remote components via application integration connectors such as COM, 3GL call-out, and OS-command call-out.

  * Web application serverin combination with the Web Request Dispatcher (WRD), a Java servlet running in a web server, the Uniface Server executes Uniface server page components.

A Uniface Server accesses databases, files, or application components that are available on the same host as itself. To access data and services on other hosts, you can connect two or more Uniface Servers via the Uniface Router. The Uniface Router is responsible for all communication between the client and server, and between servers on different hosts.

## Uniface Server Roles

By default, the Uniface Server fulfills multiple roles, but you can also use the Uniface Server as a dedicated server that fulfills only one role. 

Table 1. Uniface Server Roles Code |  Server Role |  Description  
---|---|---  
ANY (or blank) |  ANY server  |  Performs all Uniface Server functions. User name and password are not required, but you can have multiple database paths or logins.  
Database connector code (such as SOL, DB2, ORA) |  Database Server |  Connects to the database connector.   
FIL |  File Server  |  Locates Uniface resources files   
SRU |  Application Server |  Executes the remote components of a Uniface application, such as services and reports.   
S3C |  Component Server |  Calls non-Uniface components that the Uniface application needs  
  
To assign a specific role to a Uniface Server, you can do so in a connector path assignment, in the UST definition, or on the userver command line using /drv. For more information, see [Server Connector Path](Path_to_driver_assignments_F30D800E61C616F45AA09B41A5AB9335.html#concept_F30D800E61C616F45AA09B41A5AB9335__section_E8977F0BD0DE9F439FB893AD7E29A6B8), Uniface Server Types (UST), and [/drv](drv.md "Specify the role of the Uniface Server.").

**Subtopics**

  * [Shared and Exclusive Servers](sharedAndExclusiveServers.md)  
A Uniface Server can be started as a shared server, which can process requests from multiple clients, or it can be started as an exclusive server, which has a direct connection with the client. 
  * Uniface Server Types (UST)  
The Uniface Server Type (UST) is a named Uniface Server configuration. It is used by the Uniface Router to start and manage Uniface Servers and route client requests to the appropriate server or client application.
  * [Starting Uniface Servers](StartingUnifaceServers.md)  
A Uniface Server can be started by the Uniface Router or it can be started manually and registered with the Uniface Router.
  * [Configuring the Uniface Server](Configuring_the_UNIFACE_Application_Server.md)  
You need to configure the Uniface Server so that it can find the databases and Uniface files, entities, and components that it needs. 

**Related Information**  

[Configuring the Uniface Server](Configuring_the_UNIFACE_Application_Server.md "You need to configure the Uniface Server so that it can find the databases and Uniface files, entities, and components that it needs.")

[Starting Uniface Servers](StartingUnifaceServers.md "A Uniface Server can be started by the Uniface Router or it can be started manually and registered with the Uniface Router.")

Uniface Router

Uniface Web Application Server