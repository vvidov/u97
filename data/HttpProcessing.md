[📋 Table of Contents](../toc.md)

---

# Uniface HTTP Processing

HTTP is an internet protocol that provides a way for a client to send a request to a server and for the server to return a response. It is used in web applications, mobile apps, and web services to transfer data in a defined request-response cycle. This topic describes how HTTP is used in Uniface applications.

In Uniface applications:

  * The HTTP client, also known as a user agent, can be a web browser, Uniface mobile app, or the UHTTP component. 

Web browsers and mobile apps have a user interface that enables the user to directly interact with the application. The UHTTP component provides operations that can be used in any Uniface application to implement basic browser functionality or retrieve and store data in the cloud. 

  * The HTTP server is the Uniface Web Application Server, which provides access to dynamic and static server page components. 

  * The dynamic and static server page components execute operations on behalf of the client, and generate a response that usually contains an HTML page to be displayed in the browser.

## HTTP Requests 

In its simplest form, an HTTP request is a URL to which a message is sent. The URL identifies a particular component or other resource. For more information, see Uniface URL Format.

The message consists of a number of headers that describe the body of the message, followed by the message body itself. The message body may be a query string, or a block of data, such as occurrences that a user has modified in the browser and now wants to store.

Uniface transparently converts HTTP requests into data structures that can be interpreted by the server page components, and converts the generated response back into an HTTP response, Proc commands and functions in server page components are used to read and process the requests and generate the responses. For more information, see Proc for Dynamic Server Pages and Proc for Static Server Pages. 

## HTTP Reponses

An HTTP response has a similar structure, with headers describing the message followed by message itself. The response of a static server page is almost always a complete HTML page. (Static server pages can also be used to enable file downloads, so the message could conceivably be a file.) The response of a dynamic server page is a complete HTML page the first time the component is requested, but thereafter requests it may contain only the part of the page that has changed.

When the client requests a DSP for the first time, the generated response includes a JavaScript runtime engine that manages and synchronizes subsequent communication between the client and server. It can submit requests to activate server-side Proc modules, and execute responses from the server to execute for client-side JavaScript. For more information, see [DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.").

## HTTP Communication Between Client and Server

The following illustration shows the communication flow in the request-response cycle of a Uniface web or mobile application. 

Figure 1. Uniface HTTP Processing  
![How Uniface processes HTTP requests and responses.](../images/webArch.png) ![Callout number 1](../images/zzCallout1.png)|  A user agent initiates an HTTP request for a Uniface component by means of a URL. For more information, see Uniface URL Format.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The web server activates the servlet engine, which instantiates the Web Request Dispatcher (WRD). For more information, see Web Request Dispatcher (WRD).  
![Callout number 3](../images/zzCallout3.png)|  The WRD converts the HTTP request to the parameters required to activate the Uniface component, and dispatches it to the Uniface Router using the credentials specified in the WRD's configuration file (web.xml).   
![Callout number 4](../images/zzCallout4.png)|  The Uniface Router checks the credentials and forwards the request to the Uniface Server.  
![Callout number 5](../images/zzCallout5.png)|  The Uniface Server activates its HTTP portal (USYSHTTP) , which parses the HTTP headers and activates the component specified in the HTTP request.  If the component cannot be activated, it generates a response containing the error and technical details. (The contents and appearance of this error page can be configured using logicals. For more information, see Web Application Error Pages.)  
![Callout number 6](../images/zzCallout6.png)|  The component loads the request (using webget in USPs and webload in DSPs), and performs the requested actions.   
![Callout number 7](../images/zzCallout7.png)|  The component may require data from the database, which it accesses via a DBMS connector.  
![Callout number 8](../images/zzCallout8.png)|  The component then generates a response (using webgen in USPs and websave in DSPs).  (The $webinfo Proc function can be used to access the header, data, and other information required to interpret requests and generate responses. For more information, see [$webinfo](webinfo.md "Return or set information about the current web request.").)  
![Callout number 9](../images/zzCallout9.png)|  The Uniface Server then returns the response via Uniface Router to the WRD Servlet.  
![Callout number 10](../images/zzCallout10.png)|  The WRD converts the response to an HTTP response and sends it to the HTTP client.  
![Callout number 11](../images/zzCallout11.png)|  If the client is a web browser, it renders and displays the result.   

**Related Information**  

UHTTP

[$webinfo](webinfo.md "Return or set information about the current web request.")

Uniface Web Applications

[How a Uniface Web Application Works](How_Web_Application_Works.md "A Uniface web application consists of one or more components that run in a Uniface Web Application Server and are accessed from a client browser via the HTTP protocol.")