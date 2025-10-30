[📋 Table of Contents](../toc.md)

---

# Java Servlets

The Java Servlet API is a standard extension to Java that enables web application developers to extend the functionality of a web server. 

A Java servlet can run on any server that supports the Java Servlet API. Each Java servlet runs within a servlet engine and communicates with a web browser via the Java Servlet API provide by the servlet engine. For more information, consult the Java Servlet Specification 2.4 Final Release

Uniface provides two servlets, which extend web servers to run Uniface web applications:

  * WRDUniface Web Request Dispatcher for Web applications

  * SRDUniface SOAP Request Dispatcher for Web services

They handle HTTP requests received by the Web server that need to be sent to Uniface. The Uniface servlets are packed into the WRD Java archive file wrd.jar.

## Servlet Configuration

To configure a servlet, you should be aware of the following: 

  * The Java Virtual Machine must know where the servlet .jar file is located. This information is normally provided in CLASSPATH environment variable, but some servlet engines provide their own way to specify the location. 

  * The servlet engine must know that the servlet exists. This can be specified in a ASCII file or through a GUI, depending on the servlet engine. For example, the complete name of the Uniface WRD servlet is com.compuware.uniface.urd.WRDServlet. 

  * To operate correctly, a servlet needs some parameters to be set. In the case of the WRD servlet and the SRD servlet, there are several mandatory and optional configuration parameters that you can specify. These settings can be defined in an ASCII file or through a GUI, depending on the servlet engine. 

**Related Information**  

Java Servlet Engines

Web Request Dispatcher (WRD)

SOAP Request Dispatcher (SRD)

[Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.")

Configuration Settings: Uniface Servlet

wrd.jar