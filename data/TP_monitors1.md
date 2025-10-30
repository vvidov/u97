[📋 Table of Contents](../toc.md)

---

# Transaction Processing Monitors

Transaction Processing (TP) monitors constitute an extra layer between the client processes and various servers. They provide a comprehensive set of functions for scalability and dynamic load balancing, which are not available in standard client/server tools and DBMSs. 

Enterprise-wide online transaction processing systems handle large volumes of work that must be completed within a fixed time, and hundreds of users must be continually serviced to carry out their work. The information must be accessible to authorized users and other applications from various locations without compromising the security of the systems. These large systems can require additional TP management in the form of TP monitors. 

Applications that run with Uniface native middleware can also be executed on enterprise middleware without changing the application components. It is possible to develop and deploy in non-TP monitor environments, and scale up later as required, without redeveloping the application. Organizations can implement particular TP functionality incrementally, depending on their requirements for their client/server environment. Developers can then exploit the features of TP monitors , including, scalability, load balancing, dynamic application tuning, fallback path planning, distributed transaction control, and security. 

The URB architecture allows you to use enterprise middleware TP monitors .

**Subtopics**

  * [Features of TP monitors](Features_of_TP_monitors.md)  

  * [Global Transactions](Global_transactions.md)  
A global transaction is also known as a distributed transaction. It describes the work done by a resource manager anywhere in a network for a single unit of work. A global transaction can involve several services located in different server programs, and on different computers. An application program defines the start and end of a global transaction, and a single TP monitor manages the initiation and completion of the global transaction. 

**Related Information**  

[TP Monitors for Scalablity and Load Balancing](TPMonitors.md "Transaction Processing \(TP\) monitors, known as middleware, constitute an extra layer between the client processes and various servers. By offering scalability and dynamic load balancing, TP monitors affect the performance of a system.")