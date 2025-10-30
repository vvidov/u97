[📋 Table of Contents](../toc.md)

---

# Installing and Configuring Uniface on OpenVMS

Installing Uniface on OpenVMS platforms is an automatic process performed by the installation program. The deployment products you can use depend on your DLM license. 

For general information on configuring applications, see [Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly."). On OpenVMS, there is an additional file (userver.template) used by the Uniface Router to generate a startup script for the Uniface Server. This file can also be modifed to configure the Uniface Server.

## Overview

  * System Requirements for OpenVMS

  * Uniface Installation Program

  * Preparing to Install on OpenVMS

  * Installing Uniface on OpenVMS

  * [Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.")

  * [Configuring the Uniface Server](Configuring_the_UNIFACE_Application_Server.md "You need to configure the Uniface Server so that it can find the databases and Uniface files, entities, and components that it needs.")

  * Starting the Uniface Router on OpenVMS

  * Uniface Router Processing on OpenVMS

  * [Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.")

**Subtopics**

  * System Requirements for OpenVMS  

  * Preparing to Install on OpenVMS  

  * Installing Uniface on OpenVMS  
The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.
  * Uniface Router Processing on OpenVMS  

  * Starting the Uniface Router on OpenVMS  
To access a database, file, or Uniface component on OpenVMS, the Uniface Router needs to to be running. You can start the Uniface Router manually or submit it as a batch job.

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

TCP/IP and IPv6 Connector

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")

[Installing and Configuring Uniface](InstallationAndConfiguration.md "The installation program copies the directories, files, and executables required for the Uniface product components.")

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

userver.template