[📋 Table of Contents](../toc.md)

---

# Uniface Runtime Paradigm

The Uniface runtime paradigm rests on three major pillars: _Multi-platform Operation_ , _Connectivity_ , and _Technology Integration_. 

Uniface applications can be web applications, mobile apps, desktop applications, or run in the cloud, but Uniface can also be used as an integration platform connecting databases, web servers, and non-Uniface applications with each other.

  * Multi-platform supportUniface runtime executables, servers, and connectors run in a distributed environment that can include Windows, Unix, OpenVms, and iSeries platforms, as well as mobile devices. These tools can execute Uniface application components, manage connections to databases and remote servers, and interface with operating systems, devices, and character sets. For more information, see [Uniface Runtime Environment](deploymentTools.md "The Uniface runtime environment includes executables, servers, and drivers that enable Uniface to run on almost all platforms and deployment environments. It also includes tools for deploying Uniface applications into the runtime environment.") and [Platform Support](platformSupport_Intro.md "The Uniface Development Environment is a Windows application, but the Uniface applications you build with it can run on many operating systems and platforms. Uniface provides built-in mechanisms for handling input and output on all these platforms.").

  * ConnectivityUniface enables application components to connect with each other over a distributed network, and to transparently connect with a wide variety of databases, ranging from SQLite to Oracle. 

    * Application connectivitydifferent applications or components connect to each other via declared interfaces that hide the actual component implementation. For more information, see [Communicating with Other Components](component_communication.md "Instances of Uniface components can communicate with each other synchronously or asynchronously, either locally \(in the same process\), or remotely \(between different processes, which may be on different hosts\).").

    * Database connectivityapplications connect to their data sources, including relational databases, files, or directory servers. For example, an application could connect to an Oracle database, files on a server, and an LDAP server. For more information, see [Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.") and [DBMS Support](dbmsSupport_Intro.md "Uniface applications are typically enterprise applications that need to access data on one or more databases or database systems. Uniface enables applications to connect to a wide variety of data sources, including relational databases, files, or directory servers.").

    * Network connectivityclient and server machines need to be visible and accessible to each other over a network. Uniface supports TCP/IP for network communication and supplies a TCP/IP connector to enable the Uniface runtime engine to access resources on remote servers. For more information, see [TCP/IP and IPv6 Connector](TCP_IPv6.md "The TCP connector provides network connectivity via the TCP/IP protocol. It handles unsecured TCP/IP and IPv6 connections.").

  * Technology integrationUniface applications can be integrated with other components and technologies, including web servers, POP, SMTP, .NET and Java applications. The Uniface Request Broker architecture supports bidirectional communication, and synchronous or asynchronous communication between both Uniface and non-Uniface components. For more information, see [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.").

The actual deployment process is largely a matter installing the Uniface tools and application archive files on the desired machines, and configuring Uniface to find the components and resources it needs. Configuration files contain path definitions for various application resources and connectors, as well as settings that control default behavior for application and platform, and other settings that are used to integrate with other technologies. For more information, see [Deploying Applications](appDeployAndConfigure.md "Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure.") and [Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.").

**Subtopics**

  * Uniface Runtime Objects  
Uniface runtime objects are the deployable application components and resources of a Uniface application. They can include executable components and startup shells, libraries of global objects, and component descriptors. 
  * [Multi-Tier Applications](Three_tier_software_architecture.md)  
Uniface applications are typically multi-tier applications, which are split into separate tiers for user interface (presentation), business logic, and data access. 

**Related Information**  

[Uniface Applications](unifaceApplications.md "Uniface applications are typically mission-critical enterprise applications that use and maintain data stored in one or more databases, files, or other data resources. They may integrate with all kinds of non-Uniface applications, and they can be deployed on a wide variety of platforms.")