[📋 Table of Contents](../toc.md)

---

# /rpcencoded

Create an RPC/Encoded WSDL file from a Uniface signature.

/rpcencoded

## Used With

[/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.") [/mwr](mwr.md "Specify the type of middleware used for call-out or call-in when importing or exporting of interface definitions.")=ws

## Description

Without the /rpcencoded subswitch, the binding style of the exported WSDL file is Document/Literal Wrapped . With the /rpcencoded subswitch, its binding style is RPC/Encoded.

**Related Information**  

[WSDL](WSDL.md "The Web Services Description Language \(WSDL\) is an XML-based language for describing Web services and how to access them.")

[Exporting WSDL and Schema Files for Web Services Call-In](WSDL_export_facility.md "The WSDL export facility creates WSDL and XSD files from Uniface signatures. These files are used by Web service requesters to call the Web service.")