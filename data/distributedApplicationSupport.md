[📋 Table of Contents](../toc.md)

---

# Support for Distributed Applications

Uniface applications are normally distributed over networked computers, with components, data, and resources located and communicating with each other by means of various types of middleware. 

## Content Overview

The information in this collection describes the servers, connectors, and features that enable Uniface applications to be distributed over a network.

**Uniface Servers**

  * Uniface Application Middleware
  * Uniface Router
  * Uniface Server
  * Shared and Exclusive Servers

|  **Network Support**

  * Network Support
  * TCP/IP and IPv6 Connector

---|---  
**Asynchronous Messaging**

  * [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.")
  * [Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.")
  * Message API Utility
  * postmessage
  * UTIMER

|  **Database Support**

  * [DBMS Support](dbmsSupport_Intro.md "Uniface applications are typically enterprise applications that need to access data on one or more databases or database systems. Uniface enables applications to connect to a wide variety of data sources, including relational databases, files, or directory servers.")
  * [Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

 |  **Third-Party Integration**

  * Universal Request Broker
  * [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")
  * SOAP Connector
  * [COM Connector](COM_Driver_URB.md "With the COM connector, Uniface can call out to COM objects and COM clients can call in to Uniface components. Neither side of the conversation needs to know the implementation details of the other side; COM objects appear to be Uniface services and the other way around. In addition, Uniface can call remote Uniface services through the COM connector.")