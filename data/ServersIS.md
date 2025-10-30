[📋 Table of Contents](../toc.md)

---

# Uniface Servers

The location and configuration of Uniface servers and tools can affect performance.

Servers and tools used in deploying Uniface include:

  * Uniface Routerstarts and stops Uniface Application Server processes, balances the load of the overall application, and passes messages between various Uniface processes. 

  * Uniface Router Monitormonitors the performance of a Uniface Router, including the application servers and clients that use the Uniface Router. Enables you to fine-tune the performance of the Uniface Router. 

  * Uniface Application Serverenables Uniface clients to access remote resources or to execute remote components. The Uniface Router is responsible for all communication between the client and server.

  * Web Application Serverintegrates with a servlet engine running on a Web server (such as Tomcat, Apache Web Server, Netscape Enterprise Server, Microsoft Internet Information Server, and others). 

**Subtopics**

  * [Monitoring Server Performance](MonitoringRouterPerformance.md)  
You can use the Uniface Router Monitor to see how busy servers are and to check for problems.
  * [Assignments for Improved Performance](ASNSettingsForImprovedPerfromance.md)  
If many client processes access one server machine, both client and server might run out of memory. To avoid this problem and reduce the number of server processes started, make changes in the client assignment file:
  * TCP/IP Settings for Improved Performance  
The TCP/IP communication protocol is used to control network traffic. It is possible to adjust network loads by configuring the TCP connector. 
  * [Data Compression Formats](DataCompressionFormats.md)  
Transporting large amounts of data from servers to clients can result in performance problems. A possible solution is to reduce the size of the data being transferred by compressing it. This has to be balanced against the CPU time required to perform the compression. 
  * Tomcat Configuration  
Configuring Tomcat properly can result in significant performance improvements.