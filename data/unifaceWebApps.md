[📋 Table of Contents](../toc.md)

---

# Uniface Web Applications

Uniface web application components run in a Uniface Web Application Server  and are invoked by the client browser over the internet. 

To start a Uniface web application, the user uses a supported web browser to go to the URL of the main component. The URL specifies the web server and the requested component, which may be a Dynamic Server Page (DSP) or Static Server Page (USP). 

The user interface of these applications is provided by dynamic and/or static server page components, which generate and update XHTML pages. 

  * Dynamic Server Page (DSP) components provide a rich, responsive user experience. They support incremental page updates and client-side code execution, which reduces network traffic and uses resources more efficiently. 

DSP components are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses. Uniface automatically handles communication and synchronization.

  * Static Server Page (USP) components generate a complete web page very time they are activated. This makes them useful for relatively static web pages or a thin-client architecture, in which all processing is done on the server. The client is only used to consume and/or display HTML content..

All interaction passes through the serverdata is sent to the server, the server responds, and the entire HTML page is reloaded with the response. 

Communication between the client and server is synchronous, so the client has to wait until it receives a response from the server. As a result, much more data is sent back and forth between the client and server, and user interactions are much less dynamic. USPs can only be used in web applications, and are not suitable for mobile apps

Other application processing can be provided by service components that are activated by DSPs and USPs.

## HTTP Communication in Web Applications

The following illustration shows the basic communication flow in the HTTP request-response cycle of a Uniface web application. 

Figure 1. Uniface HTTP Processing  
![How Uniface processes HTTP requests and responses.](../images/webAppArch.png) ![Callout number 1](../images/zzCallout1.png)|  The client initiates an HTTP request for a Uniface component by means of a URL. For more information, see [Uniface URL Format](semanticURLs.md "Uniface supports both semantic and non-semantic URLs.").  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The web server specified by the URL activates the WRD, which converts the HTTP request into a Uniface activation request, and dispatches it to the Uniface Router. For more information, see Web Request Dispatcher (WRD).  
![Callout number 3](../images/zzCallout3.png)|  The Uniface Router directs the request to the Uniface Server. It also directs the response back to the WRD.  
![Callout number 4](../images/zzCallout4.png)|  The Uniface Server activates the requested component, passing it the headers and data in the request.   
![Callout number 5](../images/zzCallout5.png)|  When the component is executed, it interprets the request, performs requested processing, and generates a response. For example, it can retrieve and store data in a database and generate HTML containing this data.   
![Callout number 6](../images/zzCallout6.png)|  The Uniface Server sends the response back to the WRD.   
![Callout number 7](../images/zzCallout7.png)|  The WRD converts the Uniface Server response into an HTTP-compliant response, which is returned to the client by the web server.   
  
**Subtopics**

  * [How a Uniface Web Application Works](How_Web_Application_Works.md)  
A Uniface web application consists of one or more components that run in a Uniface Web Application Server and are accessed from a client browser via the HTTP protocol. 
  * [Uniface URL Format](semanticURLs.md)  
Uniface supports both semantic and non-semantic URLs. 
  * [Execution Sequence of Triggers and Operations in Web Applications](Triggers_Execution_Sequence.md)  
Each time the WRD sends an HTTP request to the application server, a sequence of triggers and operations are activated.

**Related Information**  

[Differences Between Client/Server and Web Applications](differencesBetweenCSAndWebApplications.md "When developing Uniface web applications, you need to be aware that they differ from Uniface client/server applications. They are constructed using different user interface elements, they are deployed in a different environment, and they need to be programmed differently.")

[Developing Mobile Apps](aboutMobileCrossPlatform.md "Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices.")

[Client-Server Communication in DSPs](HttpDspProcessing.md "At runtime, dynamic server pages are split into a non-persistent server layer that generates HTML, CSS, and JavaScript, and a client layer that handles user input and synchronisation with the server layer. Communication between the client and server layers is asynchronous, via HTTP requests and responses over the internet.")