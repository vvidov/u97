[📋 Table of Contents](../toc.md)

---

# Developing Web Applications

You can use Uniface to develop, test, and deploy web-based applications. Web applications have unique requirements with regard to testing and deployment, state management and authentication, data maintenance, and security. 

Uniface provides extensive support for developing rich web applications, including:

  * Complete testing and deployment environment, which includes servers and configuration files for deploying Web applications. By default, it is configured to test your web application directly from the Uniface Development Environment

  * Dynamic server pages (DSPs) and static server pages (USPs), which are specialized component types for defining the user interface

  * Specialized widgets making it possible to implement a rich user interface. 

  * Integrated WYSIWYG editor for defining the layout of server pages, and support for integrating a third-party editor

  * Triggers and Proc instructions specifically for use in Web applications, including support for client-side processing. 

  * State management mechanisms, including cookies, tables, and URL-based state management 

  * Authentication mechanisms and Proc functions for retrieving user logon information

  * Data integrity mechanisms, including hidden fields, CRC checksum and U_VERSION field methods to maintain data integrity of Web applications 

  * SOAP and Web services call-in and call-out support

Rich internet applications (RIAs) provide a user experience that matches traditional client/server and desktop applications. They feature rich user controls, faster response time, and support more interactivity than early web applications. Dynamic server pages provide built-in support for rich, interactive functionality, including incremental page updates. Static server pages are more limited, requiring manually implemented JavaScript extensions to enrich the user experience. They only support full-page updates.

**Subtopics**

  * [Developing a Uniface Web Application](Developing_Web_Application.md)  
Developing a Web application is similar to developing any other Uniface application, but at each stage there are web-specific issues you need to address.
  * [Uniface Web Applications](unifaceWebApps.md)  
Uniface web application components run in a Uniface Web Application Server  and are invoked by the client browser over the internet. 
  * [Server Pages](serverPages.md)  
Server page components provide the user interface for Web applications. They only allow functionality that supports Web pages, providing all component and HTML properties that are not determined by the browser.
  * [Dynamic Server Pages](DynamicServerPages.md)  
Dynamic Server Pages(DSP) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.
  * [Static Server Pages](Server_Pages.md)  
Static Server Page components define the user interface of web application pages that must be processed as complete pages. 
  * [Configuring the Web Test Environment](Testing_Server_Pages_in_UDE.md)  
Uniface provides a default web environment that allows you to test your web applications in the Uniface Development Environment. This is automatically configured for the installation, but if you have configured the Development Environment differently, you can configure it to match your environment and preferences.
  * [Debugging in a Web Environment](Debugging_in_a_Web_environment.md)  
Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled. 
  * [Server Page Editor](Server_Page_Editor_1.md)  
The Server Page Editor enables you to create the user interface of Uniface Web applications. It consists of the Component Editor and an integrated web page editor. 
  * [State and Session Management](StateAndSessionManagement.md)  
All Uniface server pages are stateless and therefore need to explicitly store and manage state information so that it is available for the duration of the HTTP session. To understand session and state management in Uniface, it is useful to examine what happens with state information in the course of an HTTP session. 
  * [Authentication for Uniface Web Applications](Authentication.md)  
When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.
  * [Deploying Uniface Web Applications](Deploying_UNIFACE_Web_applications.md)  
The Uniface default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine for testing and deploying Uniface web applications. For production deployment, you can configure another web server and servlet engine to run Uniface applications after installation. 
  * [Web Security Guidelines](webSecurityGuidelines_Intro.md)  
Web applications present developers with more security challenges than a desktop or client/server application. Application and network security can no longer be treated as separate realms, and web applications are responsible for maintaining user state and addressing the many security threats that arise out of the open nature of the web.
  * [Bringing Client/Server Applications to the Web](to_web.md)  
Web applications are built on a completely different architecture from client/server applications, so converting a Uniface client/server application is not simply a matter of creating a new user interface. You need to address issues such as state management, data persistence, data retrieval, security and authentication, and much more. You will probably need to redesign and reprogram the application. 
  * [Web Technologies](UNIFACE_support_for_Web_technologies.md)  
The Uniface Web Application Server supports a wide range of Internet standards and web functionality. These include Internet mail, directory servers, and all major browsers and web servers that support web standards such as HTTP 1.1 and the Java servlet API. The Uniface Web Application Server allows developers to exploit these capabilities without detailed knowledge of the underlying technology. 

**Related Information**  

Web Services