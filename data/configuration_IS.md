[📋 Table of Contents](../toc.md)

---

# Configuring Applications

Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly. 

The complexity of the environment determines the complexity of the configuration process. To configure Uniface on a standalone machine is much simpler than to configure a client/server environment with the Uniface Router, Uniface Server, and multiple databases.

Configuring Uniface products relies heavily on assignment files to specify paths and protocols, and on initialization or configuration files to customize the application.

The documentation in this collection describes the general use of configuration files, path assignments and redirection, and assignment settings to configure Uniface and Uniface applications. 

For information on configuring Uniface to run on specific platforms and databases, or with other technologies, see topics in the following collections:

  * Platform Support

  * Database Connectors

  * [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")

**Subtopics**

  * [Configuration Files](configurationFiles.md)  
Uniface configuration files include assignment files, initialization files, and web application files.
  * [Assignment Files](Assignment_file.md)  
A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior. 
  * Paths and Path Assignments  
A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.
  * Initialization Settings and Files  
Initialization settings are primarily used to configure the user interface of a Uniface application on a specific platform. On Windows, they are defined in global initialization file called usys.ini. On other platforms, they are defined as environment variables (or the equivalent logical or data area). On all platforms, it is possible define a local initialization file for the application. Settings in the local file usually take precedence over those in the global file or environment variables.
  * Uniface and the Registry  
On Windows, Uniface saves logical printers, application layout state, command line history, and other settings in the Windows Registry.
  * Configuring the Uniface IDE  
You can configure the Uniface IDE to use you preferred database as a Repository, set user preferences, and configure SCCS integration.
  * Configuring the Uniface Router  
To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.
  * Configuring the Uniface Server  
You need to configure the Uniface Server so that it can find the databases and Uniface files, entities, and components that it needs. 
  * Configuring the Web Test Environment  
Uniface provides a default web environment that allows you to test your web applications in the Uniface Development Environment. This is automatically configured for the installation, but if you have configured the Development Environment differently, you can configure it to match your environment and preferences.