[📋 Table of Contents](../toc.md)

---

# Configuring the Web Environment on Windows

Uniface provides a complete web deployment environment for testing and deploying web applications and web services. The default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine. However, after installation, you can configure another web server and servlet engine to work with Uniface. 

## Before You Begin

To configure your own web environment for Uniface, you need:

  * Web server capable of connecting to a servlet engine that is compliant with the 2.3 Java servlet specification. 

  * Uniface Web Application Server (WASV), consisting of the Uniface Server, the Uniface Router, and the Uniface Web Request Dispatcher (WRD)

![Note icon](../images/note_icon.gif)Note: The following procedure is not required if the default web environment is used.

To configure the web environment:

  1. Configure the web server and servlet engine to run Uniface servlets. For more information, see [Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.").

  2. Configure the Uniface Web Application Server. For more information, see [Configuring the Uniface Web Application Server](configuringTheWASV.md "The Uniface Web Application Server \(WASV\) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.").

  3. If you want to run the Tomcat servlet engine under Microsoft IIS, see [Configuring Microsoft IIS to Use Tomcat](ConfiguringIIStUseTomcat.md "By default, a Uniface installation uses its own Apache Tomcat web server and servlet engine. However, for deployment, it is possible to use the Microsoft Internet Information Services \(IIS\) web server and Tomcat as the servlet engine."). 

**Subtopics**

  * [Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md)  
Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.
  * [Configuring the Uniface Web Application Server](configuringTheWASV.md)  
The Uniface Web Application Server (WASV) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.
  * [Configuring Microsoft IIS to Use Tomcat](ConfiguringIIStUseTomcat.md)  
By default, a Uniface installation uses its own Apache Tomcat web server and servlet engine. However, for deployment, it is possible to use the Microsoft Internet Information Services (IIS) web server and Tomcat as the servlet engine. 
  * [Configuring the Tomcat SecurityManager](ConfiguringTomcatSecurityManager.md)  
By default, the Apache Tomcat web server delivered with Uniface is installed with the SecurityManager enabled, which protects the web server from untrusted applets running in the browser. 

**Related Information**  

Deploying Uniface Web Applications

[Deploying a Uniface Web Service](Call_in_to_UNIFACE_from_Web_service_client_1.md)