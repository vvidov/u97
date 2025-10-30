[📋 Table of Contents](../toc.md)

---

# Uniface Directory Structure

After installation, the Uniface product directory contains the software for the Uniface Development Environment, and the servers and connectors that support it and the applications you develop with it. 

The Uniface product directory contains the following main subdirectories:

  * commonincludes common components, executable and binary files, configuration files, and a single Tomcat web server.

  * unifacecontain all files that are specific to the Development Environment 

Both directories contain a number of subdirectories, including: 

  * \common\adm and \uniface\admconfiguration files. 

  * \common\components and \uniface\componentsapplication components 

  * \common\usysUAR, URR, and DIS files containing the runtime components required for deployment

  * \uniface\sqlSQL scripts for creating Repository tables in supported databases

  * \uniface\webappsvirtual root directory for the product's Web applications. The Tomcat Web server (located in common) is configured to use these directory locations.

On Windows, the default location of the data directory is C:\Users\UserAccount\Documents\Uniface Version. It contains the data outputs created with the Uniface Development Environment, including the Repository, compiled components, log files, and other files required by your application. 

A number of these directories are specified in predefined USYS path logicals, ensuring that each Uniface product or application can locate the files appropriate to its environment.

**Related Information**  

USYS Path Logicals

[Development Repository](apsRepositories.md "Uniface development objects are stored in the Repository. During installation, SQLite is installed as the default Repository, but you can use any supported SQL-capable DBMS.")