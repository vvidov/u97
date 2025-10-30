[📋 Table of Contents](../toc.md)

---

# Platform Support

The Uniface Development Environment is a Windows application, but the Uniface applications you build with it can run on many operating systems and platforms. Uniface provides built-in mechanisms for handling input and output on all these platforms. 

The documentation in this collection describes how Uniface handles keyboard input and output to screens and printers on various platforms.

**Subtopics**

  * [Character Sets](inputAndOutput.md)  
Uniface applications can run on many platforms and operating systems, each with their own input and output devices, and their own character sets. Internally, Uniface has its own function codes to define appearance and behavior, and it uses Unicode as its internal character set. 
  * Translation Tables  
To mediate between itself and the external environment, Uniface uses _translation tables_. Translation tables provide input and output mappings between platform-specific device codes and Uniface functions, and between external and internal character sets. Uniface provides translation tables for the platforms it supports, but you can customize these or use them to create your own tables.

**Related Information**  

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

TCP/IP and IPv6 Connector

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")

Developing for Windows CE