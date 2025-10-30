[📋 Table of Contents](../toc.md)

---

# /ent

Specify entity name for import interface definitions to integrate call-out. 

/ent=EntityName

## Used With

[/sti](sti.md "Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.")

## Description

Specifies the name assigned to the new entity that is generated when when using /sti. The facility only generates new entities and processing is cancelled if it finds a matching name in the Repository. 

It is optional to specify an entity name if you are processing a COBOL program; the facility creates an entity name based on the program ID. An entity name is required if you are processing a COBOL copybook.