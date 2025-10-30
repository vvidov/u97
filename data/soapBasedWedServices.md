[📋 Table of Contents](../toc.md)

---

# SOAP-Based Web Services

Uniface provides the facilities for creating and using SOAP-based web services.

  * WSDL import and export functionality for SOAP-based web services. WSDL files can be imported as Uniface signatures for call-out, or generated so that clients can call-in to Uniface web services. For more information, see WSDL.

  * Pre-defined callback operations that are called before or after a SOAP request is handled. The SOAP callback operations make it possible to add or interpret SOAP header elements, encrypt or decrypt parts of the SOAP envelope, provide SOAP fault error handling, or perform other desired processing of the SOAP envelope. For more information, see SOAP Callback Operations.

  * The Uniface SOAP connector, which prepares and interprets the SOAP messages. For more information, see SOAP Connector.

**Subtopics**

  * WSDL  
The Web Services Description Language (WSDL) is an XML-based language for describing Web services and how to access them. 
  * [Call-In to Uniface From a Web Service Client](Call_in_to_UNIFACE_from_Web_service_client.md)  
A Uniface service can be deployed as a web service by exporting the service's interface definition into a WSDL file, publishing it on the web site, and deploying the service in the Uniface web service deployment environment. Clients that use the Uniface web service need to send a WSDL request to get the interface definition of this service, and send web service requests to call operations provided in the service.
  * [Call-Out from Uniface to a Web Service](Call_out_from_UNIFACE_to_a_Web_service_1.md)  
A Uniface application can call a Web service via the Uniface SOAP connector.
  * SOAP Connector  
The Uniface SOAP connector handles call-out to Web services. It translates Uniface activate statements into XML (based on data type mapping between Uniface and the web service XML schema), creates the SOAP envelope, sends the request, and receives and parses the reply. 
  * SOAP Callback Operations  
SOAP callback operations are pre-defined operations that are called before or after a SOAP request is handled for web services call-in or call-out. The callback operations make it possible to add or interpret SOAP header elements, encrypt or decrypt parts of the SOAP envelope, provide SOAP fault error handling, or perform other desired processing of the SOAP envelope. 
  * SOAP Error Handling  
Uniface uses the SOAP protocol for web services call-in and call-out. If an error occurs during execution of a web service, the web service sends a SOAP fault as a response.
  * Web Services Call-In API  
The Web services call-in API provides a (deprecated) mechanism for implementing enhanced security for Web services. It allows you to execute your own 3GL code prior to Uniface processing the SOAP envelope, and just after Uniface has processed the SOAP request.