[📋 Table of Contents](../toc.md)

---

# SOAP Connector

The Uniface SOAP connector handles call-out to Web services. It translates Uniface activate statements into XML (based on data type mapping between Uniface and the web service XML schema), creates the SOAP envelope, sends the request, and receives and parses the reply. 

Connector  |  Description  
---|---  
Mnemonic: |  SOP  
Supported Version: |  U2.0, U1.0   
  
## Supported Versions

  * U2.0supports the binding styles allowed by WS-I Basic Profile 1.1. They are RPC/Literal, Document/Literal Wrapped, and Document/Literal Bare.

  * U1.0supports only RPC/Encoded binding style and is limited to Microsoft Windows because it uses the Microsoft SOAP Toolkit.

![Note icon](../images/note_icon.gif)Note: This connector is provided for backward compatibility. It is not supported on 64-bit clients. For new applications, it is best to use the SOAP connector U2.0.

For more information on binding styles, see WSDL.

The following illustrations show how a Uniface component calls out to a Web service via SOAP connectors U1.0 and U2.0:

Figure 1. Call-Out Using U2.0 SOAP Connector  
![Graphical content.](../images/WebServicesCalloutU20.jpg)

Figure 2. Call-Out Using U1.0 SOAP Connector  
![Graphical content.](../images/WebServicesCallout.jpg)

**Subtopics**

  * [Configuring the SOAP Connector](ConfigureUNIFACEforWSCallOut.md)  
To use Uniface functionality for web services call-out, you need to choose a Uniface SOAP connector and configure it. 
  * SOAP Connector Options  
You can set the default SOAP connector options using the USYS$SOP_PARAMS setting in the [DRIVER_SETTINGS] section of the assignment file. They can be overridden for specific components in the [SERVICES_EXEC]section. and they can be set dynamically using the $signatureproperties Proc function. 

**Related Information**  

WSDL

[Secure HTTP Connections (HTTPS)](secure_connection.md "A secure connection refers to an internet connection based on HTTPS, a security-enhanced variation of HTTP. With HTTPS, both the server and any potential clients use digital certificates to encrypt the data and validate the peers involved in the connection. Specify https:// in the URL of documents or web pages that are protected by a secure connection.")