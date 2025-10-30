[📋 Table of Contents](../toc.md)

---

# Features of TP monitors

TP monitors offer the following features:

  * Scalabilitya TP monitor multiplexes multiple clients to a server process. Sharing servers, also called funneling, allows large numbers (thousands) of clients to use a small pool of server processes. In addition, DBMS sessions are shared and these processes require a smaller set of database connections. This further reduces resource usage on the server. 

  * Dynamic load balancingthe TP monitor intelligently distributes requests from all clients across a pool of server processes. Each server is given a loading. For example, if a higher loading is given to a fast server, this server handles more requests. This load balancing feature of TP monitors moves across hardware boundaries. The pool of processes runs on multiprocessor servers or clusters of servers, while the TP monitor directs the processing request to the optimum location. 

  * Fallback pathTP monitors are also used for the fallback path. In a multiserver environment, individual servers can be shut down without affecting running applications. The monitor automatically restarts failed servers. 

  * Distributed transaction controlTP monitors handle transactions through a global transaction manager. The manager executes transactions for operations at multiple locations. 

  * Heterogeneous transaction controloperations that include updates to several resources, such as RDBMSs and Message Queue handlers, are handled as true transactions by TP monitors. 

  * SecurityTP monitor middleware has strong built-in security control. The end user enters a single-user ID and password for all distributed access. The system administrator specifies the applications and components to be accessed. TP monitor middleware supports high-security levels including encryption.