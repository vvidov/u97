[📋 Table of Contents](../toc.md)

---

# Deploying Uniface Web Applications

The Uniface default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine for testing and deploying Uniface web applications. For production deployment, you can configure another web server and servlet engine to run Uniface applications after installation. 

To deploy a Uniface web application, you need the following:

  * Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification. 

  * Uniface Web Application Server, consisting of the Uniface Server, the Uniface Router, and the Uniface Web Request Dispatcher (WRD)

For more information, see How a Uniface Web Application Works.

  1. Prepare the files and directories that need to be available in the web server. For more information, see Creating and Deploying a Web Application WAR File.

  2. Configure a web server and servlet engine to run the Uniface servlets. For more information, see [Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.").

  3. Configure the web deployment environment. For more information, see [Configuring the Uniface Web Application Server](configuringTheWASV.md "The Uniface Web Application Server \(WASV\) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.").

  4. Remove testing-related assignment settings and so on for a better performance. For more information, see Improving Performance of Web Applications.

  5. Optionally, customize the error messages. For more information, see Web Application Error Pages.

## What to Do Next

Depending on the purpose and audience of the application, you may need to select a domain name to serve as the address for your web site. For more information, see Obtaining a Domain Name.

**Subtopics**

  * Creating and Deploying a Web Application WAR File  
In the web server, deploy the web resources used by the Uniface web application.
  * Profile Characters in Web Applications  
In Web applications, the GOLD character is not recognized, so it is not possible to use the normal Uniface profile characters, such as GOLD * or GOLD ?. 
  * Improving Performance of Web Applications  
Although Uniface applications are infrastructure independent at deployment, significant performance enhancements can be achieved by paying attention to the design of your applications, and the operation of your Web server.
  * Web Application Usability and Legal Issues  
There are a number of important issues that you should address when creating a Web site. 
  * Obtaining a Domain Name  
Domain names serve as the address for a Web site. Selecting and protecting your domain name is one of the most important issues in the creation of the your Web site. 

**Related Information**  

Uniface Web Application Server

Web Request Dispatcher (WRD)