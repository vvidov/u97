[📋 Table of Contents](../toc.md)

---

# System Requirements for Unix and Linux

Uniface supports many different platforms and databases, but not all products and functionality are available on each platform. 

For the supported platforms and databases, consult the readme.html file or the Platform Availability Matrix. 

The deployment products you can use depend on your license.. 

For information on configuring database and network connectors, and other integration support, see Uniface documentation, and consult your database and third-party product documentation.

## Installation Limitations

![Caution icon](../images/caution_icon.jpg)Caution:

The installed directory structure changed significantly in Uniface 9.4. As a result, it is recommended that you not install Uniface over an existing installation.

## User Environment

When installing Uniface on Unix platforms, you need to create a user ID, home directory, and ensure that setup scripts for DBMS, network, or GUI products are executed. If the Uniface Router and the Uniface Server are to run under different accounts, the Uniface Router (urouter) needs to run under the root account.

## Licenses

Uniface's Distributed License Management (DLM) software is bundled with Uniface. 

Before installing Uniface, you must install DLM. For details, refer to the DLM documentation. 

During installation, you are prompted for the DLM location, which will be added to the library path in the file insunis so that Uniface can find the required DLM libraries. 

## Web Server

The default installation includes a fully configured Apache Tomcat HTTP Server and servlet engine. If you already have your own web server, you can configure it to run Uniface applications after installation.

Uniface web-based applications can be used with any web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification. These include:

  * Apache Tomcat HTTP Server and servlet engine

  * IBM WebSphere 

  * IBM HTTP Server 

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

[TCP/IP and IPv6 Connector](TCP_IPv6.md "The TCP connector provides network connectivity via the TCP/IP protocol. It handles unsecured TCP/IP and IPv6 connections.")

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")

[Installing Uniface on Unix and Linux](Perform_a_basic_UNIFACE_install.md "The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.")