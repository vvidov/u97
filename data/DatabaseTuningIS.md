[📋 Table of Contents](../toc.md)

---

# Database Tuning

The DBMS is the system layer that an application must access directly. Uniface interacts with a DBMS via a DBMS-specific connector. The DBMS contributes to the system load, so it is an area of interest for performance optimization. 

You should tune the DBMS after the application is optimized, because a DBMS often serves other applications too, and might already be optimized for those situation. DBMS tuning is a vast area on its own and requires DBMS-specific expertise. Areas that can be addressed include: 

  * Partitioning the DBMS in the infrastructure 

  * Scaling and balancing the various DBMS processes 

  * Size and structure of shared (real) memory 

  * Size and structure of the DBMS files 

  * Splitting volumes, such as data and indexes for the same table on separate disks. 

You should also pay particular attention to tuning the Uniface driver for the DBMS. Issues that play a role include a number of parameters for managing real memory required for communicating with the DBMS. For more information, see the specific Uniface connector documentation for the database and the relevant database documentation.

**Subtopics**

  * Open Cursors  
Each entity of a Uniface form opens a cursor in the database. If not enough cursors are available, cursors are swapped in memory, raising the potential for memory collisions and crashes. 
  * Tuning Tips for Oracle Databases  
Oracle database can be tuned to improve performance with a Uniface application.
  * Informix  
The Informix database connector can be tuned to improve performance with a Uniface application.
  * Tuning Tips for Microsoft SQL Server  
The Microsoft SQL Server can be tuned to improve performance with a Uniface application.

**Related Information**  

Database Connectors