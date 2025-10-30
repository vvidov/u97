[📋 Table of Contents](../toc.md)

---

# /drv

Specify the role of the Uniface Server. 

/drv=ServerCode

## Argument

ServerCode representing the server role. 

Table 1. Uniface Server Roles Code |  Server Role |  Description  
---|---|---  
ANY (or blank) |  ANY server  |  Performs all Uniface Server functions. User name and password are not required, but you can have multiple database paths or logins.  
Database connector code (such as SOL, DB2, ORA) |  Database Server |  Connects to the database connector.   
FIL |  File Server  |  Locates Uniface resources files   
SRU |  Application Server |  Executes the remote components of a Uniface application, such as services and reports.   
S3C |  Component Server |  Calls non-Uniface components that the Uniface application needs  
  
## Description

The /drv command line switch is used only with the userver.exe executable to set the role of the Uniface server instance. 

**Related Information**  

userver