[📋 Table of Contents](../toc.md)

---

# Client-Server Communication in DSPs

At runtime, dynamic server pages are split into a non-persistent server layer that generates HTML, CSS, and JavaScript, and a client layer that handles user input and synchronisation with the server layer. Communication between the client and server layers is asynchronous, via HTTP requests and responses over the internet.

Asynchronous makes parallel processing possible, providing a more responsive and dynamic user experience. Once the request has been sent, the sender does not wait for a response before proceeding to the next request. For example, an end user can change the value of an input field while waiting for another part of the data to be updated by the server. 

The following illustration shows the basic communication flow in the HTTP request-response cycle of a Uniface web or mobile app that uses dynamic server pages. 

Figure 1. Uniface HTTP Processing  
![How Uniface processes HTTP requests and responses.](../images/httpDspCommunication.png) ![Callout number 1](../images/zzCallout1.png)|  When the application is started, the client sends an HTTP request for the main DSP component to the server.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  The web server activates the WRD, which converts the HTTP request into a Uniface activation request, and dispatches it to the Uniface Server, via the Uniface Router.   
![Callout number 3](../images/zzCallout3.png)|  The Uniface Server activates the requested DSP, passing it the headers and data in the request.   
![Callout number 4](../images/zzCallout4.png)|  When the component is executed, it interprets the request, performs requested processing, and generates a response. For example, it can retrieve and store data in a database and generate HTML containing this data.   
![Callout number 5](../images/zzCallout5.png)|  The Uniface Server sends the response back to the WRD and removes the server-side DSP instance.  The response includes the HTML and CSS required to render the layout and data, as well as a JavaScript-based runtime engine, which provides the mapping between the client and server sides of the component . )  
![Callout number 6](../images/zzCallout6.png)|  The WRD converts the Uniface Server response into an HTTP-compliant response, which is returned to the client by the web server.   
![Callout number 7](../images/zzCallout7.png)|  Subsequent communication between the client and server layers of the DSP is handled by Uniface's JavaScript runtime engine.  
  
**Subtopics**

  * Race Conditions and Data Blocking  
In DSPs, all communication between the client browser and the web server is asynchronous, which can lead to data conflicts resulting from competing parallel requests and responses. Uniface enables you to define data scope declarations that can prevent these conflicts.
  * Request Queue for DSP Requests and Responses  
All requests to activate an operation or trigger in a DSP are managed by the request queue, which is an in-browser mechanism that marshals requests received from the DSP instance and dispatches them to the server or the client-side instance, as appropriate.
  * Input and Output Scope  
Uniface provides a data scoping mechanism to control the data that is included in the execution of DSP triggers and operations, whether they are executed on the client or on the server. All data is blocked until the result of the trigger or operation is processed by the browser. While blocked, the data cannot be modified by the enduser (there is no point because it will be overwritten anyway). Any trigger or operation requests in the queue that use the same data are put on hold until the data is unblocked again.
  * [Dynamic Scope](DynamicScoping.md)  
Dynamic scoping makes it possible to determine the scope of an operation or trigger when instance names are not known, and to store only DSPs that have been modified. 
  * Promises  
A promise is a placeholder for the return value of an operation that has been called asynchronously. It enables you to specify subsequent actions to be performed with that value when it is eventually received.