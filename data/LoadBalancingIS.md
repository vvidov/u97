[📋 Table of Contents](../toc.md)

---

# Load Balancing

Load balancing entails distributing the application components, databases, servers, and processing to make best use of the available resources. This can affect both where application files are located and when processing takes place.

Software components can be stored and executed on various locations in the infrastructure. The disks for storage and the processors for execution can reside on different locations of the network, even if they are used by the same component. Components that handle end-user interaction run on client machines, while background processes normally run on server machines. 

A major criterion for where a process or file should reside is the impact on the system load. To prevent or reduce processing contention, reconsider a component's storage, execution path, or both. Application partitioning measures aim to balance the system load across the infrastructure. 

**Subtopics**

  * [Application Partitioning](ApplicationPartioning.md)  
The possibilities for partitioning are determined when the system and software architecture are defined. A crucial prerequisite for partitioning is that all components represent the same type of functionality, such as presentation logic, application logic, transaction handling, background processing, and generating reports.
  * Load Balancing Over Time  
A system can be overloaded during certain periods and be almost idle during other periods. If this is the case, there are opportunities for more efficient use of the system.
  * [Application Deployment Files](DOLFiles.md)  
Application files can reside on servers and on clients.
  * TP Monitors for Scalablity and Load Balancing  
Transaction Processing (TP) monitors, known as middleware, constitute an extra layer between the client processes and various servers. By offering scalability and dynamic load balancing, TP monitors affect the performance of a system.
  * Load Balancing with Tomcat  
Uniface uses Apache Tomcat as its default web server. It serves both static content, such as HTML pages and images, and dynamic content, such as JSPs and servlets (such as the Uniface WRD). However, it is not as fast for delivering static content as some other web servers. It is therefore preferable to use a dedicated web server for web requests and static content, and a dedicated servlet container such as Tomcat for dynamic content.