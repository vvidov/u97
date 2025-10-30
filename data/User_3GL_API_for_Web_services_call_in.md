[📋 Table of Contents](../toc.md)

---

# Web Services Call-In API 

The Web services call-in API provides a (deprecated) mechanism for implementing enhanced security for Web services. It allows you to execute your own 3GL code prior to Uniface processing the SOAP envelope, and just after Uniface has processed the SOAP request. 

![Note icon](../images/note_icon.gif)Note: The functionality provided by this 3GL API is now available using SOAP callback operations. For new development, use the callback operations rather than the API functions. For more information, see [SOAP Callback Operations](SOAPCallbackOperations.md "SOAP callback operations are pre-defined operations that are called before or after a SOAP request is handled for web services call-in or call-out. The callback operations make it possible to add or interpret SOAP header elements, encrypt or decrypt parts of the SOAP envelope, provide SOAP fault error handling, or perform other desired processing of the SOAP envelope.").

There are a number of different methods proposed for providing extra security for Web services using SOAP. Uniface does not directly support any of these proposals, but does provide a mechanism for users to implement their own enhanced security. 

The API provides hooks into the Web services call-in that allow you to execute your own 3GL code prior to Uniface processing the SOAP envelope and just after Uniface has processed the SOAP request. In this way, your 3GL code has access to any information that is contained in the SOAP header. This could be a digital signature or information about the encoding. In addition to the SOAP envelope, information that was gathered in the Web server is also made available. 

## API Functions

An implementation must provide one or both of the two main functions soap_pre_request() and soap_post_request(), and can optionally provide the soap_rel_buf() function.

Specify the entry points in your own 3GL library for the Web services call-in functions, for example:

     [USER_3GL]
    d:\uniface\3gl\soaphandler (soap_pre_request, soap_post_request, soap_rel_buf)

The API function names are fixed, but you have your choice of name (and location) of the library.

**Subtopics**

  * [soap_post_request](soap_post_request.md)  
Receives the SOAP envelope containing the reply that Uniface produced and returns the SOAP envelope to be sent as a reply to the Web server.
  * [soap_pre_request](soap_pre_request.md)  
Receives the SOAP envelope just before Uniface would normally process it, and returns either an amended SOAP envelope that Uniface processes, or returns an error message that will be encapsulated in a SOAP Fault element and sent as a reply to the Web server.
  * [soap_rel_buf](soap_rel_buf.md)  
Releases the buffer used for the amended SOAP envelope buffer or clears the context area, if dynamic memory allocation is used.
  * [Server Variables for Pre- and Post-Requests](ServerVariablesForPreAndPostRequests.md)  
The functions soap_pre_request() and soap_post_request() take a list of server variables as the first parameter. 

**Related Information**  

[Call-In to Uniface From a Web Service Client](Call_in_to_UNIFACE_from_Web_service_client.md "A Uniface service can be deployed as a web service by exporting the service's interface definition into a WSDL file, publishing it on the web site, and deploying the service in the Uniface web service deployment environment. Clients that use the Uniface web service need to send a WSDL request to get the interface definition of this service, and send web service requests to call operations provided in the service.")

[SOAP Faults](SOAP_Faults.md "SOAP messages are XML-based, and the SOAP protocol defines a SOAP Fault element for returning remote errors to the caller.")