[📋 Table of Contents](../toc.md)

---

# Installing and Configuring Uniface on iSeries

To install Uniface on iSeries, you need to extract the installation program and related files to an IFS share. After installing Uniface, you can configure Uniface to work with your preferred databases and web servers.

The information provided in this collection is specific to iSeries. For information on configuring database connectors, network access, and on integrating with other technologies, see the Related information links.

**Subtopics**

  * [Installing Uniface on the iSeries](Installing_UNIFACE_on_the_iSeries.md)  
The Uniface installation program and related files are provided in a self-extracting zip file, which must be extracted to an IFS share. 
  * [Configuring Uniface on iSeries](ConfigureUServerOniSeries.md)  
To configure Uniface, you need to edit assignment files of the Uniface Router, Uniface Servers, and client applications so that they can locate and access databases and files on iSeries. 
  * [Configuring for Web Deployment on iSeries](Configuring_the_WRD_with_WebSphereApplicationServerExpress.md)  
To set up a Uniface Web environment, you need to configure the various pieces of the Web Application Server architecture to work with each other.
  * [Deploying and Running Uniface Applications on iSeries](RunningUnifaceAppsOnIseries.md)  

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

[TCP/IP and IPv6 Connector](TCP_IPv6.md "The TCP connector provides network connectivity via the TCP/IP protocol. It handles unsecured TCP/IP and IPv6 connections.")

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")

[Installing and Configuring Uniface](InstallationAndConfiguration.md "The installation program copies the directories, files, and executables required for the Uniface product components.")

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")