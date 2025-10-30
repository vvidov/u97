[📋 Table of Contents](../toc.md)

---

# Web Request Dispatcher (WRD)

The Uniface Web Request Dispatcher (WRD) is a Java servlet that is responsible for brokering requests and maintaining connections between web servers and the Uniface Router. The WRD communicates with the Uniface Server via the Uniface Router. 

The WRD receives requests from a client browser via the Web server and dispatches these requests to Uniface via a middleware module. A connection is established to the Uniface Router, that assigns the request to the Uniface Server for processing. 

The internal structure of the WRD includes a middleware module for Uniface TCP/IP that creates the connection to the Uniface Server (via the Uniface Router). 

The WRD Java servlet runs in web servers that support the Java Servlet API, versions 2.3 through 3.0, and requires J2SE 1.6 or higher. The WRD servlet makes it possible to deploy Uniface web applications on any platform. 

The WRD servlet is delivered, together with the SOAP Request Dispatcher (SRD) servlet, as part of the WRD Java archive file wrd.jar. 

## Servlet Engine

Some web servers cannot directly invoke servlets, so you must configure them with a servlet engine. To integrate the WRD with a web server, you must configure a servlet engine (such as Tomcat) with the WRD. The servlet engine handles a pool of WRD servlet instances and typically limits their number. All servlet instances communicate with the Uniface Router that handles the Uniface Server pools. 

**Related Information**  

[Java Servlets](Java_servlets.md "The Java Servlet API is a standard extension to Java that enables web application developers to extend the functionality of a web server.")

[Java Servlet Engines](Java_servlet_engine.md "A Java servlet engine is a runtime shell that manages and invokes servlets for users using the Java Virtual Machine, thereby adding Java servlet functionality to a Web server.")

wrd.jar

[Creating and Deploying a Web Application WAR File](Prepare_your_Web_environment.md "In the web server, deploy the web resources used by the Uniface web application.")