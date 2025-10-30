[📋 Table of Contents](../toc.md)

---

# WSDL

The Web Services Description Language (WSDL) is an XML-based language for describing Web services and how to access them. 

Before a Uniface application can call a Web service (call-out), it needs to import the WSDL file of this Web service using the WSDL Import facility.

When a Uniface service is published as a Web service (call-in), its interface needs to be exported into a WSDL file using the WSDL Export facility.

## Binding Styles

A WSDL document can have different binding styles to define the message format and how the service is bound to a protocol. There are four binding styles, each suited to a specific situation. Some styles are compliant with WS-I Basic Profile 1.1 and Simple SOAP Binding Profile 1.0. 

All the binding styles are supported by Uniface Web service call-out. For Web service call-in, the default binding style of Uniface WSDL files is the Document/Literal Wrapped style, which is the style best suited to most situations. You can also use the RPC Encoded style.

Table 1. Uniface Support for Binding StylesBinding Style | Compliant with WS-I Basic Profile 1.1 and Simple SOAP Binding Profile 1.0  | Supported by Uniface SOAP Connector | Uniface Exported WSDL  
---|---|---|---  
RPC/Encoded | No | U1.0 This version is still available for backward compatibility. For new applications, it is best to use U2.0. | With /rpcencoded subswitch  
RPC/literal | Yes | U2.0 | No  
Document/literal Wrapped | Yes | U2.0 | Yes  
Document/literal Bare | Yes | U2.0 | No  
  
For more information on these styles, see  and .

**Related Information**  

[Importing WSDL Definitions for Web Services](WSDLImportFacility.md "Importing a WSDL file creates a Uniface signature for the web service so that Uniface components can activate operations on the web service. Use the command line command /sti /mwr=ws WSDL \(the WSDL import facility\) to import the file.")

Exporting WSDL and Schema Files for Web Services Call-In

[SOAP Connector](SOAP_driver.md "The Uniface SOAP connector handles call-out to Web services. It translates Uniface activate statements into XML \(based on data type mapping between Uniface and the web service XML schema\), creates the SOAP envelope, sends the request, and receives and parses the reply.")