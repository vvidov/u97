[📋 Table of Contents](../toc.md)

---

# /mod

Specifies the application model to which Uniface objects are added when importing WSDL definitions for call-out. 

/mod=ModelName

## Used With

[/sti](sti.md "Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.")

## Parameters

ModelNamenew or existing application model name; maximum 32 characters, starting with alphabetic character. 

## Description

If there is no existing model with the specified name, an application model is generated and added to the Repository.

If the name is longer than 32 characters, it is truncated to 32 characters. 

If an application model name begins with non-alphabetic characters, they are removed from the name. If the resulting name is null, the name FILLER is generated.