[📋 Table of Contents](../toc.md)

---

# Installing and Configuring Uniface

The installation program copies the directories, files, and executables required for the Uniface product components.

![Note icon](../images/note_icon.gif)Note: Always install Uniface into a clean directory or library. Do not install over an existing Uniface installation.

Uniface supports many different platforms, but not all products and functionality are available on each platform, so check the installation requirements for each product. 

The products installed depend on the platform and the license that you have. For details on supported platforms and products, see the Platform Availability Matrix.

For products that work with Uniface, such as databases, Web servers, transaction monitors, and so on, see the documentation supplied for the product. For other products supplied with Uniface, consult the instructions provided in the Uniface distribution.

After installation, most Uniface products must be configured before they can be used. For more information, see [Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly."). For information on configuring database and network connectors, and other integration support, see documentation on the specific product.

The readme file contains additional information about installation and configuration. This information takes precedence over the current documentation.

**Subtopics**

  * Installing and Configuring Uniface on Microsoft Windows  
To install Uniface on Microsoft Windows, run the setup.exe installation program and respond to the prompts as required. You can then configure Uniface to work with your preferred databases and web servers.
  * Installing and Configuring Uniface on Windows CE  
Uniface for Windows Mobile is delivered as a CAB file that can be copied or installed onto a mobile device.
  * Installing and Configuring Uniface on Unix and Linux Platforms  
To install Uniface on Unix and Linux platforms run the installation program. After installation, you can configure Uniface to work with your preferred databases and web servers. 
  * Installing and Configuring Uniface on iSeries  
To install Uniface on iSeries, you need to extract the installation program and related files to an IFS share. After installing Uniface, you can configure Uniface to work with your preferred databases and web servers.
  * Installing and Configuring Uniface on OpenVMS  
Installing Uniface on OpenVMS platforms is an automatic process performed by the installation program. The deployment products you can use depend on your DLM license. 
  * UAR, DOL, and URR Files on OpenVMS and iSeries  
On some platforms, Uniface may encounter performance problems with reading UAR, DOL, and URR files if they have been transferred using FTP.

**Related Information**  

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

TCP/IP and IPv6 Connector

[Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")