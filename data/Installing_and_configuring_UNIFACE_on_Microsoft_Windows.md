[📋 Table of Contents](../toc.md)

---

# Installing and Configuring Uniface on Microsoft Windows

To install Uniface on Microsoft Windows, run the setup.exe installation program and respond to the prompts as required. You can then configure Uniface to work with your preferred databases and web servers.

The information provided in this collection is specific to Microsoft Windows. For information on configuring the Uniface Router, Uniface Server, databases, network access and on integrating with other technologies, see the Related information links.

**Subtopics**

  * System Requirements for Microsoft Windows  
Uniface supports many different platforms and databases, but not all products and functionality are available on each platform. 
  * Uniface Installer for Windows  
The Uniface installer prompts you for the information it needs, and provides on-screen guidance to help you make the appropriate choices.
  * [Installing Uniface on Windows](InstallingUnifaceAPS_Windows.md)  

  * Uniface Directory Structure  
After installation, the Uniface product directory contains the software for the Uniface Development Environment, and the servers and connectors that support it and the applications you develop with it. 
  * [Development Repository](apsRepositories.md)  
Uniface development objects are stored in the Repository. During installation, SQLite is installed as the default Repository, but you can use any supported SQL-capable DBMS.
  * Upgrading From a Previous Release of Uniface 9  
Existing users of Uniface products can upgrade to the current release if they are using a previous release (such as 9.6) of the same version (Uniface 9). 
  * Manually Creating and Deleting Uniface Router and Server Accounts  
If the installer was unable to create accounts for the Uniface Router and Uniface Server on Microsoft Windows, you can manually create these accounts.
  * [Authorizing Users on Microsoft Windows Platforms](Authorizing_users_on_Microsoft_Windows_XP.md)  
To authorize users to access the Uniface Server, you need to create a local user group on the Microsoft Windows system on which the Uniface Server will run. You can then add to the group the user accounts that are allowed to access the Server.
  * [Configuring a Different Database as the Repository](CreateNonDefaultRepository.md)  
Uniface uses SQLite as its default Repository. To use another database, you need to configure the Uniface Development Environment after it is installed.
  * [Configuring the Web Environment on Windows](Configuring_the_WebApplication_Server_on_Microsoft_Windows.md)  
Uniface provides a complete web deployment environment for testing and deploying web applications and web services. The default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine. However, after installation, you can configure another web server and servlet engine to work with Uniface. 
  * [Configuring Uniface to Use a Specific JRE](ConfiguringUnifaceJRE.md)  
You can configure Uniface to use a different Java Runtime Environment (JRE) than the one selected during installation.

**Related Information**  

[Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.")

[Configuring the Uniface Server](Configuring_the_UNIFACE_Application_Server.md "You need to configure the Uniface Server so that it can find the databases and Uniface files, entities, and components that it needs.")

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

TCP/IP and IPv6 Connector

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")