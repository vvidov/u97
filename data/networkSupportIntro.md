[📋 Table of Contents](../toc.md)

---

# Network Support

Uniface supports TCP/IP for communication over a network or the internet. Each Uniface installation includes the TCP network connector. 

In a typical Uniface application, client components run on a local device (desktop, browser, or mobile) and connect to a central server to access data and remote components. The server hosts the Uniface Router, which is responsible for receiving client requests on designated ports, and establishing the physical connections to Uniface Servers, which in turn perform the requested action (executing an operation, retrieving data from a database, and so on). For more information, see Uniface Application Middleware.

Each client may have multiple connections which go to different Uniface Servers. These are logical connections, and each logical connection may pass over several physical connections: 

  * Between Uniface client and Uniface Router 

  * From Uniface Router to Uniface Server 

  * From a shared Uniface Server to Uniface Router, or 

  * Between an exclusive Uniface Server and the Uniface client

The TCP connector provides network connectivity via the TCP/IP protocol. It handles the physical connection for the TCP/IP protocol, but does not provide a secure connection. It supports both the TCP4 (IPv4) and TCP6 (IPv6) versions of the TCP/IP protocol. For more information, see TCP/IP and IPv6 Connector.

**Related Information**  

Uniface Router

Uniface Server