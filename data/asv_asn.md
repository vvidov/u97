[📋 Table of Contents](../toc.md)

---

# wasv.asn

The wasv.asn file is a basic assignment file for the Web Application Server. 

Type| Value  
---|---  
Default location: | UnifaceInstallDir\uniface\adm  
  
## Description

The wasv.asn file is created during installation of Uniface. As defined in the default urouter.asn file, the Web Application Server uses this assignment file to answer remote-browser requests for USPs. 

The wasv.asn file contains only WASV-specific settings such as codebase and log file definitions. It includes a database assignment file for path-to-database redirections, which, by default, point to the SQLite development database.

You can modify the file to suit your own environment.

**Related Information**  

Uniface Web Application Server

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")

[[WEB]](_WEB_225B808AD92F49F29C5037DBB9B2F050.html "The \[WEB\] section contains assignment settings that are applicable to the Uniface Web Application Server \(WASV\).")