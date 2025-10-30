[📋 Table of Contents](../toc.md)

---

# Apache Tomcat

Apache Tomcat is an open-source HTTP web server and servlet engine. It is delivered with Uniface as part of both its development and deployment installation suites.

The Tomcat server delivered with Uniface is automatically installed and configured during installation so that you can use Uniface from the initial installationyou can test, debug, and deploy web applications without first having to install and configure a separate web server and servlet engine. 

However, you can configure another servlet engine that meets your own requirements to run the Uniface web applications. Uniface servlets run in web servers that support the Java Servlet API, versions 2.3 through 3.1, and require JRE 1.5 or higher. 

Tomcat uses the Java Runtime Environment, which must be installed either as part of the Uniface installation or elsewhere on the machine.

By default, Tomcat is installed as a service with the SecurityManager enabled. The SecurityManager uses the privileges set in the file ../common/tomcat/conf/catalina.policy to protect the web server from unauthorized access. 

The Tomcat service is started automatically after installation, and when the machine is started.

For more information about Tomcat, see tomcat.apache.org.

**Related Information**  

Configuring a Web Server for Uniface Applications

Configuring Uniface to Use a Specific JRE

Configuring the Tomcat SecurityManager

Uniface Web Application Server

Java Servlet Engines

Java Runtime Environment