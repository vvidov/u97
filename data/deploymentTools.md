[📋 Table of Contents](../toc.md)

---

# Uniface Runtime Environment

The Uniface runtime environment includes executables, servers, and drivers that enable Uniface to run on almost all platforms and deployment environments. It also includes tools for deploying Uniface applications into the runtime environment.

The runtime environment can be configured to run on a large number of platform and database configurations, which constitute the deployment environment. For details of the platforms and databases that Uniface supports, see the Platform Availability Matrix.

Table 1. Uniface Runtime Environment  Product Component |  Description  
---|---  
Interpreter  |  A platform-specific process that interprets and executes compiled application components and libraries.  
Application Resources |  Runtime objects (compiled components and startup shells, global objects, descriptors), HTML files, images, and other files that make up an application. They are normally deployed in Uniface archive files (UAR).  
Uniface Server |  A server-based process that enables Uniface clients to access remote resources or execute remote components.   
Uniface Router |  A multithreaded process that manages Uniface Servers, including starting and stopping them, load balancing, and message handling between processes.  
Uniface Router Monitor |  A Uniface application used to monitor and fine-tune the performance of the Uniface Router.  
[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.") |  Drivers that handle the connection between Uniface and a variety of DBMSs. Uniface provides a specific connector for each DBMS that it supports.  
Uniface Web Application Server (WASV)  |  A deployment engine that enables you to deploy Uniface applications on the Web. It integrates a web server, with the Uniface Server, Uniface Router, and WRD.  
Web Request Dispatcher (WRD) |  A Java servlet responsible for brokering requests and maintaining connections between Web servers and the Uniface Router.   
SOAP Request Dispatcher (SRD) |  A Java servlet responsible for brokering SOAP requests and WSDL requests.  
Uniface Anywhere |  A platform for Web computing that delivers Uniface applications to virtually any computer connected to the Internet.   
  
**Related Information**  

Deployment Models