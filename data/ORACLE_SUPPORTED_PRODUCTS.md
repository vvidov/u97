[📋 Table of Contents](../toc.md)

---

# Supported Oracle Products

Uniface supports the Oracle RDBMS, as well as the database options shown in the following table: 

Table 1. Oracle Options Supported by Uniface Oracle Product  |  Required  |  Supported  |  Recommended   
---|---|---|---  
Procedural Option  |  No  |  Yes  |  Yes   
Distributed Option  |  No  |  Yes  |  No   
Parallel Server  |  No  |  Yes  |  No   
  
Uniface has the following extra functionality when it is connected to an Oracle server with the Procedural Option: 

  * Uniface creates and uses stored packages which improve performance. 

  * PL/SQL (including stored procedure calls) can be used in the SQL Workbench and in the sql Proc statement. 

The functionality enabled by the Distributed Option and Parallel Server is transparent to Uniface. 

SQL*Net is supported by Uniface. 

## Unsupported Products

The following Oracle products are not supported by Uniface: 

  * SQL*Module 3GL 

  * SQL*Connect 

  * Trusted Oracle