[📋 Table of Contents](../toc.md)

---

# /bare

Import a Document/Literal WSDL file using the Document/Literal Bare binding style.

/bare

## Used With

[/sti](sti.md "Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.") /mwr=ws

## Description

Using the SOAP connector U2.0, Uniface imports a WSDL file according to its binding style. However, you can force a Document/Literal WSDL file to be imported as Document/Literal Bare using the /bare subswitch.

With the /bare switch, a Document/Literal WSDL file is imported using the Document/Literal Bare binding style, even if its original binding style is Document/Literal Wrapped. Otherwise, a Document/Literal WSDL file is imported using its defined binding style. 

## Example: Using /bare

    /sti /mwr=ws /bare 

**Related Information**  

[Importing WSDL Definitions for Web Services](WSDLImportFacility.md "Importing a WSDL file creates a Uniface signature for the web service so that Uniface components can activate operations on the web service. Use the command line command /sti /mwr=ws WSDL \(the WSDL import facility\) to import the file.")