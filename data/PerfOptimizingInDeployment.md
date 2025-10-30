[📋 Table of Contents](../toc.md)

---

# Deployment Considerations for Performance and Scalability

There are a number of measures you can take to improve performance an scalability when configuring and deploying your application.

During deployment, you can do the following to improve performance:

  * Consider placing frequently used Uniface objects, such as UAR, DOL, and URR files, forms, and services, on the client for faster performance.

  * Balance loads over infrastructure, for example, direct heavy processing loads to high-performance servers, or dynamically direct requests to available servers.

  * Balance loads over time, deferring batch processes to off-peak hours.

  * Tune the database to use database-specific functionality. If the application has been designed or implemented to be DBMS-independent, it is possible to switch to a more powerful DBMS. However, this reduces portability and makes it more difficult to change the database.

  * Install additional computing resources, such as additional memory, higher-speed servers, or additional data storage.

For more information about improving performance with deployed applications, see Uniface Memory Use, [Load Balancing](LoadBalancingIS.md "Load balancing entails distributing the application components, databases, servers, and processing to make best use of the available resources. This can affect both where application files are located and when processing takes place."), Uniface Servers, and [Database Tuning](DatabaseTuningIS.md "The DBMS is the system layer that an application must access directly. Uniface interacts with a DBMS via a DBMS-specific connector. The DBMS contributes to the system load, so it is an area of interest for performance optimization.").

**Subtopics**

  * [Load Balancing](LoadBalancingIS.md)  
Load balancing entails distributing the application components, databases, servers, and processing to make best use of the available resources. This can affect both where application files are located and when processing takes place.
  * Uniface Servers  
The location and configuration of Uniface servers and tools can affect performance.
  * [Database Tuning](DatabaseTuningIS.md)  
The DBMS is the system layer that an application must access directly. Uniface interacts with a DBMS via a DBMS-specific connector. The DBMS contributes to the system load, so it is an area of interest for performance optimization.