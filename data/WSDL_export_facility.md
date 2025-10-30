[📋 Table of Contents](../toc.md)

---

# Exporting WSDL and Schema Files for Web Services Call-In

The WSDL export facility creates WSDL and XSD files from Uniface signatures. These files are used by Web service requesters to call the Web service. 

The functionality of the WSDL export facility is provided by the command line switch: 

/sto /mwr=ws ServiceName

It generates a corresponding WSDL file in the project directory. The name of the WSDL file is ServiceName with the suffix dlw, for example, ServiceNamedlw.wsdl. 

![Note icon](../images/note_icon.gif)Note: If the web service component is located in a subsystem, you need to recompile the signature using /sig ServiceName, before exporting the WSDL file. This ensures that the WSDL export facility creates a WSDL with the correct target namespace.

If complex data types such as Uniface Entity and Occurrence data types are used in the Uniface service, it also generates XSD files (XML Schema Definition) for each complex data type used in the Web service. 

The binding style of the generated files is Document/Literal Wrapped. If they need to be in the RPC/Encoded binding style, use the /rpcencoded subswitch:

/sto /mwr=ws /rpcencoded ServiceName

Uniface data types in the signature are mapped into XML schema data types in the WSDL and XSD files. For more information, see [Data Type Mapping for Web Service Call-In](Data_Mapping_Call_In.md "Uniface data types differ from the data types defined in the XML Schema Definition \(XSD\). To support Uniface Web service call-in, the Uniface data types must be mapped to the XML schema data types.").

For deployment, put the generated WSDL and XSD files in the directory WebServerDir\webapps\uniface\WEB-INF\wsdl, for example, UnifaceInsDir\tomcat\webapps\uniface\WEB-INF\wsdl.

The XSD files are referenced in the WSDL file. The references use relative paths, so the generated WSDL and XSD files must be kept together and not put in separate directories.

**Related Information**  

[/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")

[Creating and Deploying a Web Application WAR File](Prepare_your_Web_environment.md "In the web server, deploy the web resources used by the Uniface web application.")