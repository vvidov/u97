[📋 Table of Contents](../toc.md)

---

# Customized Database Connectors

Uniface provides DBMS connectors for most industry-recognized relational database systems, but you can also build your own. The use of connectors to support I/O interaction with DBMSs enables a Uniface application to be independent of the databases in use. 

Database connectors are software modules that implement a well-defined set of functions for a particular DBMS. They translate Uniface I/O requests into the Data Definition Language (DDL) or Data Manipulation Language (DML) of a DBMS using the database's API. 

The DBMS connector interface of the Uniface runtime system uses connector function calls to communicate with all the DBMS connectors. The connector itself communicates with the DBMS through the Application Programming Interface (API) of the DBMS. 

Figure 1. DBMS Connector in the Uniface Architecture  
![Graphical content.](../images/connectors2.jpg)

The core of a typical API is a set of library functions. The API defines how to exchange data between the DBMS and the DBMS connector. If a query language is supported, the API defines the syntax and semantics of the language. Ensure you are very familiar with the API of your DBMS before attempting to write a DBMS connector. 

**Subtopics**

  * [Uniface Products that Use Connectors](Products_that_use_connectors.md)  

  * [DBMS Conectors on a Network](Networking.md)  
Uniface supports multiple DBMS connectors and multiple network connections. Uniface applications can connect to the DBMS connector directly or remotely.