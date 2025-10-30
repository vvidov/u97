[📋 Table of Contents](../toc.md)

---

# Call-Out from Uniface to a Web Service

A Uniface application can call a Web service via the Uniface SOAP connector.

To do so, you need to import the WSDL file that describes the interface of the Web service and then activate the web service using the WSDL signature. The SOAP connector is responsible for preparing, transmitting, receiving and interpreting the SOAP request and response.

Uniface provides two SOAP connectors, U1.0 and U2.0, but for most applications it is best to use U2.0, because it supports the binding styles allowed by WS-I Basic Profile 1.1. The U1.0 connector supports only RPC/Encoded binding style and is limited to Microsoft Windows because it uses the Microsoft SOAP Toolkit. 

Web services call-out functionality in Uniface supports authentication for proxy servers and Web servers, as well as certificate-based verification for HTTPS web services. 

## Authentication

For Web services call-out, a SOAP request is sent from a client application over the Internet to a web server using the HTTP protocol.

Depending on the setup, the SOAP request may have to be sent through a proxy server on the client side, which allows (or prevents) it being sent through the firewall. Optionally, the proxy server may need to be supplied with a user name and password before it allows access to the Internet. Usually this is a global setting, depending on the client network environment.

Web servers may also require user and password authentication to gain access to a particular web service.

## Security

Uniface supports cURL verification for HTTPS. HTTPS server verification allows clients to verify the server identity using certificates that are present in the key store of the Web server and, optionally, at the client. For more information, see Secure HTTP Connections (HTTPS).

**Subtopics**

  * [Calling Web Services from Uniface](Call_out_from_UNIFACE_to_a_Web_service.md)  
To call out to a web service, use the Uniface import facility (/sti /mwr=ws) from the Uniface command line.
  * Importing WSDL Definitions for Web Services  
Importing a WSDL file creates a Uniface signature for the web service so that Uniface components can activate operations on the web service. Use the command line command /sti /mwr=ws WSDL (the WSDL import facility) to import the file.
  * Generating Complex Parameters for Web Services  
When importing a WSDL, a parameter containing complex data is defined as a string data type. As the developer, you need to provide the complex data as a well-formed XML string. To help in this task, you can use the /gen switch to generate example XML and/or entities. 
  * Data Type Mapping for Web Service Call-Out  
A web service can contain any of the data types defined in the XML Schema Definition (XSD). This includes data types that Uniface does not support. The Uniface WSDL import facility maps each XML schema data type into a Uniface data type. 
  * Complex Nested Parameters  
During WSDL Import with the U2.0 Soap connector, Uniface examines the parameters of web service operations for their complexity. If Uniface cannot handle a parameter because of its complexity, it defines that parameter as a string.

**Related Information**  

SOAP Connector