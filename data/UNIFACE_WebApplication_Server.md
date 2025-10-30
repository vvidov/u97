[📋 Table of Contents](../toc.md)

---

# Uniface Web Application Server

The Uniface Web Application Server (WASV) is the Uniface backend of a web application.

It consists of the following: 

  * Uniface Server running under the name wasv. For more information, see [Uniface Server](UNIFACE_Application_Server.md "The Uniface Server is a server-based process that enables Uniface clients to access remote resources or execute remote components. It can act as a data server, a file server, or an application server, and also provides web application support.").

  * Uniface Router. For more information, see [Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.").

  * Web Request Dispatcher, a Java servlet running in a servlet engine of a web server. For more information, see Web Request Dispatcher (WRD).

Uniface also provides a SOAP Request Dispatcher for web services. [SOAP Request Dispatcher (SRD)](UNIFACE_SOAP_Request_Dispatcher.md "The Uniface SOAP Request Dispatcher \(SRD\) is a Java servlet that is responsible for brokering SOAP requests and WSDL requests.")

The WASV can be integrated with any web server capable of connecting to a servlet engine that is compliant with the Java servlet specification. The default installation includes the Apache Tomcat HTTP Server and servlet engine, but if you already have your own web server, you can configure it to run Uniface applications after installation. 

**Subtopics**

  * [SOAP Request Dispatcher (SRD)](UNIFACE_SOAP_Request_Dispatcher.md)  
The Uniface SOAP Request Dispatcher (SRD) is a Java servlet that is responsible for brokering SOAP requests and WSDL requests. 
  * Web Request Dispatcher (WRD)  
The Uniface Web Request Dispatcher (WRD) is a Java servlet that is responsible for brokering requests and maintaining connections between web servers and the Uniface Router. The WRD communicates with the Uniface Server via the Uniface Router. 

**Related Information**  

[How a Uniface Web Application Works](How_Web_Application_Works.md "A Uniface web application consists of one or more components that run in a Uniface Web Application Server and are accessed from a client browser via the HTTP protocol.")

[Java Servlets](Java_servlets.md "The Java Servlet API is a standard extension to Java that enables web application developers to extend the functionality of a web server.")

[Apache Tomcat](ApacheTomcat.md "Apache Tomcat is an open-source HTTP web server and servlet engine. It is delivered with Uniface as part of both its development and deployment installation suites.")

[Configuring the Uniface Web Application Server](configuringTheWASV.md "The Uniface Web Application Server \(WASV\) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.")

[Configuring for Web Deployment on iSeries](Configuring_the_WRD_with_WebSphereApplicationServerExpress.md "To set up a Uniface Web environment, you need to configure the various pieces of the Web Application Server architecture to work with each other.")