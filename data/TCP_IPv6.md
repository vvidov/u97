[📋 Table of Contents](../toc.md)

---

# TCP/IP and IPv6 Connector

The TCP connector provides network connectivity via the TCP/IP protocol. It handles unsecured TCP/IP and IPv6 connections. 

Mnemonic: |  TCP  
---|---  
Supported versions: |  TCP4 (IPv4) and TCP6 (IPv6).  
Supported applications |  All Uniface applications and servers including:

  * Uniface client applications
  * Uniface Server
  * Uniface Router
  * Uniface Router Monitor
  * Uniface Debugger
  * Web Request Dispatcher
  * Asynchronous Messaging (postmessages)

The Router Monitor must connect to the Uniface Router using TCP4. It cannot use TCP6 connections, although it can display both TCP4 and TCP6 connections.  The Uniface Debugger can use TCP6 for its connections. The host name specified in the /deb switch determines the protocol. It is also possible to create a udbg.asn file that contains the settings described above to influence the choice of protocol.   
  
**Subtopics**

  * [Host Identification for TCP/IP](tcpHostIdentification.md)  
The TCP connector supports both the TCP4 (IPv4) and TCP6 (IPv6) protocols. The protocol used depends on the format of the IP address of the host, and how it is specified.
  * [TCP Connector Options](TCP_ConnectorOptions.md)  
You can assign connector options by setting USYS$TCP_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

**Related Information**  

[Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.")

Uniface Application Middleware