[📋 Table of Contents](../toc.md)

---

# Call-In to Uniface From a Web Service Client

A Uniface service can be deployed as a web service by exporting the service's interface definition into a WSDL file, publishing it on the web site, and deploying the service in the Uniface web service deployment environment. Clients that use the Uniface web service need to send a WSDL request to get the interface definition of this service, and send web service requests to call operations provided in the service.

## Web Service Deployment Environment

The Uniface web service deployment environment consists of the following: 

  * Servlet engine running in a web serverUniface provides a complete web service deployment environment, using Apache Tomcat as the web server and servlet engine. You can also use other web servers and servlet engines.

  * SOAP Request Dispatcher (SRD)the SRD handles the request for WSDL files directly. It handles the request for web services by activating the appropriate Uniface service component via the Uniface Router, SOAP call-in connector and Uniface Server. For more information, see SOAP Request Dispatcher (SRD).

  * Uniface RouterFor more information, see Uniface Router.

  * Uniface ServerFor more information, see Uniface Server.

For more information, see [Deploying a Uniface Web Service](Call_in_to_UNIFACE_from_Web_service_client.md).. Uniface also provides an API that enables you to implement your own enhanced security for web services. For more information, see Web Services Call-In API.

## How Web Services Call-in Works

Figure 1. Call-in Request for WSDL. 

This illustration shows the components involved in a call-in request for a WSDL:

![Graphical content.](../images/Tomcat_Axis_UServer.jpg)

The following events occur:

  1. A client constructs a request for a WSDL and sends it to the web server, for example,

  2. The request is received by the web server, for example Tomcat.

  3. The web server redirects the request to the SRD servlet.

  4. The SRD retrieves the theService.wsdl file from the location, for example,

UnifaceInsDir\tomcat\webapps\uniface\WEB-INF\wsdl

  5. The SRD replaces @@UnifaceLocationPlaceholder@@ in theService.wsdl with the HTTP server address, for example, 

  6. The SRD passes the content of theService.wsdl back to the web server, which passes it back to the client.

Figure 2. Call-in Request for Web Service. 

This illustration shows the components involved in a call-in request for a web service.

![Graphical content.](../images/SOAP_UNIFACE_2.jpg)

The following events occur:

  1. A client constructs a web service request and sends it to the web server, for example Tomcat.

  2. The web server redirects the request to the SRD servlet.

  3. The SRD extracts the request and activates the appropriate Uniface service component over the Uniface network. In more detail:

     1. The SOAP call-in connector detects that the request is a SOAP request and unpacks it.

     2. The SOAP call-in connector maps SOAP data types to Uniface data types.

     3. The SOAP call-in connector activates the operation defined in the SOAP request with the given parameters. 

  4. The Uniface service component handles the operation.

If this is an asynchronous communication, there is no further activity. For synchronous communication, a response must be passed back, as follows:

  1. The Uniface service component returns the return data. In more detail:

     1. The SOAP call-in connector maps the Uniface data types back to SOAP data types and constructs a SOAP response containing the return data.

     2. The SOAP response is passed back over the Uniface network to the SRD.

  2. The SRD receives the response over the Uniface network, extracts the SOAP response, and passes it back to the web server.

  3. The web server passes it back to the client.

**Subtopics**

  * [Deploying a Uniface Web Service](Call_in_to_UNIFACE_from_Web_service_client.md)  

  * Exporting WSDL and Schema Files for Web Services Call-In  
The WSDL export facility creates WSDL and XSD files from Uniface signatures. These files are used by Web service requesters to call the Web service. 
  * Data Type Mapping for Web Service Call-In  
Uniface data types differ from the data types defined in the XML Schema Definition (XSD). To support Uniface Web service call-in, the Uniface data types must be mapped to the XML schema data types.
  * Date, Time, and Time Zones for Web Services  
Web services are often used worldwide, where the client can be on one side of the world and the server on the other side. This has an impact on the handling of time and date information passed to and from the web service. The local time at the client side might differ by a number of hours from the local time at the server side. 
  * Security Considerations for Web Service Call-In  
When Uniface is configured to allow web service call-in, the web server is available to receive HTTP requests. Depending on its location, it could be available to anyone on the internet. Even if it is behind a firewall, it is still vulnerable to attacks over the intranet.