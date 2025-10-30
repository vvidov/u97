[📋 Table of Contents](../toc.md)

---

#  Deployment Models

Uniface applications can be deployed according to a variety of deployment models, suitable for local, distributed, or internet access.

Typically, the application's database is on a central server with access provided via TCP/IP network connectors and DBMS connectors. However, it is possible for an application to access data in multiple sources (DBMS, files) and multiple locations (distributed DBMS tables).

The application design determines to what degree applications can be partitioned and distributed over multiple clients and servers. A three-tier application architecture provides more flexibility and scalability. In this case, services can be concentrated on one or more central servers which are accessed by client applications (client/server or Web-based). The Uniface Router manages client access to Uniface Servers, regardless of their location.

You can choose one deployment model or combine them according to the nature of the application and the deployment environment. 

Table 1. Deployment ModelsModel | Description  
---|---  
Local deployment | All application components are installed on one machine. If multiple users use this application, it is installed on each user's machine. This model is suitable for small-scale applications in which users do not share data, or upload local data periodically to a central server, and for prototyping or testing applications.  Example: Uniface Application Architecture  
Network deployment | All application components are installed on servers. End users use the application via an internet or network connection.  This model is typically used for deploying Web applications. It can also be used for deploying client/server applications, especially when users are located at the same location. This model relies on consistent network or internet access, sufficient server capacity, and a well-implemented application. Depending on the geographical distribution, and the number of users, you may need to set up several identical servers for better performance. Example: Uniface Web Application.  
Local/network deployment model | Some components (usually presentation components) are installed on client machines, others on servers.  This model is suitable for large-scale, complex applications. If servers are properly tuned and the components of the application are reasonably distributed in each machine, it can achieve a good result. However, maintaining and tuning the application is more difficult than other models.  Examples: Client/Server With Remote DBMS and Distributed Client/Server Applications.  
  
**Subtopics**

  * Uniface Web Application  
A Uniface Web application is a typical example of network deployment. A Web application must be deployed in servers. Clients access the application from a browser via the internet.
  * Client/Server With Remote DBMS  

  * Distributed Client/Server Applications  
In a desktop or client/server Uniface application, Form components run on the client to provide the user interface, and Service components run on remote servers to access databases and provide centralized processing.