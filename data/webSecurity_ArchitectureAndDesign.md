[📋 Table of Contents](../toc.md)

---

# Architecture and Design Considerations for Web Security

To understand the threats to web security and to help you prevent and counter these threats, you need to understand the processes and components that make up a web application, how the data flows through the application, and the trust boundaries. 

## Communication Stack for a Web Application

The following illustration shows the communication stack of a Uniface web application, including the components and processes that make up the application, and the data flow of an HTTP request and response. The dotted lines indicate the trust boundaries.

Figure 1. Web Communication Stack  
![Graphical content.](../images/webCommunicationStack.png)

![Callout number 1](../images/zzCallout1.png)|  The web browser (or other user agent, such as the UHTTP component) sends an HTTP request to web server (Tomcat) via the network.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  Tomcat starts a WRD servlet, which forwards the request to the Uniface Router (urouter). It uses information stored in the web.xml file, which contains a MIDDLEWARE parameter holding Uniface Router's server name and the port on which the Uniface Router is listening, as well as Uniface Router user name and corresponding password.   
![Callout number 3](../images/zzCallout3.png)|  The Uniface Router checks the credentials and forwards the request to the Uniface Server (userver), adding information stored in the Router's assignment file (urouter.asn).   
![Callout number 4](../images/zzCallout4.png)|  The Uniface Server calls the USYSHTTP component which parses the HTTP headers and activates the component specified in the HTTP request.  
![Callout number 5](../images/zzCallout5.png)|  The component may require data from the database, via the database connector.  
![Callout number 6](../images/zzCallout6.png)|  The Uniface Server then returns the request via Uniface Router to the WRD Servlet.  
![Callout number 7](../images/zzCallout7.png)|  The servlet returns the request to the HTTP client.  
![Callout number 8](../images/zzCallout8.png)|  If the client is a web browser, it renders and displays the result.   

**Related Information**  

[How a Uniface Web Application Works](How_Web_Application_Works.md "A Uniface web application consists of one or more components that run in a Uniface Web Application Server and are accessed from a client browser via the HTTP protocol.")