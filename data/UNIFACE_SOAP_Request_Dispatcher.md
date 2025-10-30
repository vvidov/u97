[📋 Table of Contents](../toc.md)

---

#  SOAP Request Dispatcher (SRD)

The Uniface SOAP Request Dispatcher (SRD) is a Java servlet that is responsible for brokering SOAP requests and WSDL requests. 

The SRD Java servlet supports the Java Servlet API 2.1. It is easily configured for any Web server that supports the Java Servlet API. Because Java is a platform-independent language, the SRD Java servlet makes it possible to deploy, for example, Uniface Web services on any platform. The SRD servlet is delivered, together with the WRD servlet, as part of the WRD Java archive file wrd.jar. 

The following illustration shows how the SOAP Request Dispatcher works:

Figure 1. Uniface SOAP Request Dispatcher  
![Graphical content.](../images/SOAP_request_dispatcher.jpg)

For SOAP requests, the SRD communicates, via the Uniface Router and the SOAP driver, with the Uniface Application Server (UServer). The SRD is also capable of handling WSDL requests, which are handled by the SRD without the interaction of the Uniface Application Server.

## WSDL Requests

WSDL requests are handled by the SRD without intervention by any other product. It retrieves the WSDL from disk, dynamically adds the HTTP server address of the Web server, and returns the data. For the SRD to handle WSDL requests, the WSDL files, and all referenced XSD files, must exist in the directory WEB-INF/wsdl of the Web application.

## SOAP Requests

SOAP requests are dispatched to Uniface via a middleware module. A connection is established to the Uniface Router, that assigns the request to the Uniface Application Server (UServer) for processing. The Uniface Application Server detects that the request is a SOAP request and passes it to the SOAP driver for conversion.

## Servlet Engine

Some Web servers cannot directly invoke servlets, so you must configure them with a servlet engine. To integrate the Uniface SOAP Request Dispatcher with a Web server, you must configure a servlet engine (such as Tomcat) with the SRD. The servlet engine handles a pool of servlet instances and typically limits their number. All servlet instances communicate with the Uniface Router that handles the Uniface Application Server pools. 

**Related Information**  

[Java Servlet Engines](Java_servlet_engine.md "A Java servlet engine is a runtime shell that manages and invokes servlets for users using the Java Virtual Machine, thereby adding Java servlet functionality to a Web server.")

wrd.jar

[Configuring the Web Environment on Windows](Configuring_the_WebApplication_Server_on_Microsoft_Windows.md "Uniface provides a complete web deployment environment for testing and deploying web applications and web services. The default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine. However, after installation, you can configure another web server and servlet engine to work with Uniface.")

[Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.")