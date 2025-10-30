[📋 Table of Contents](../toc.md)

---

# /mwr

Specify the type of middleware used for call-out or call-in when importing or exporting of interface definitions.

/mwr=MiddlewareType { OptionalMiddlewareSubswitches }

## Used With

  * [/sti](sti.md "Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.")

  * [/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")

## Parameters

  * MiddlewareTypeone of the following values:

    * wsWeb service definitions (WSDL). For more information, see [Importing WSDL Definitions for Web Services](WSDLImportFacility.md "Importing a WSDL file creates a Uniface signature for the web service so that Uniface components can activate operations on the web service. Use the command line command /sti /mwr=ws WSDL \(the WSDL import facility\) to import the file.") and [Exporting WSDL and Schema Files for Web Services Call-In](WSDL_export_facility.md "The WSDL export facility creates WSDL and XSD files from Uniface signatures. These files are used by Web service requesters to call the Web service.")..

    * comCOM type libraries

  * OptionalMiddlewareSubswitches:

    * [/bare](bare.md "Import a Document/Literal WSDL file using the Document/Literal Bare binding style.")

    * [/dataonly](dataonly.md "Create entities and models.")

    * [/gen](gen.md "Generate sample XML, which describes what is required for each complex parameter, or where possible, generate entities for complex data.")

    * [/mod](mod.md "Specifies the application model to which Uniface objects are added when importing WSDL definitions for call-out.")

    * /nosig

    * /pid

    * /pth

    * /verbose

## Description

The MiddlewareType determines the additional switches and parameters that can be specified when importing with /sti and exporting with /sto.