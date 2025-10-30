[📋 Table of Contents](../toc.md)

---

# TP Monitors for Scalablity and Load Balancing

Transaction Processing (TP) monitors, known as middleware, constitute an extra layer between the client processes and various servers. By offering scalability and dynamic load balancing, TP monitors affect the performance of a system.

Scalability plays a role if there are many concurrent users. Instead of having a server process for every client process, the number of server processes are adjusted to the system load. Combining the processing of several client requests can result in a substantial decrease of the resources needed by the server processes. 

Figure 1. Scaling  
![Scaling](../images/Scaling.jpg)

Dynamic load balancing means that the system load caused by a single client process is distributed across several server processes. Processing individual parts of the system load at the most appropriate location increases the system's throughput. 

Figure 2. Load Balancing  
![load balancing](../images/LoadBalancing.jpg)

**Related Information**  

Transaction Processing Monitors