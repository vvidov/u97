[📋 Table of Contents](../toc.md)

---

# Define Entity Interface Template

Create an entity interface template for use in subsequent entity interface definitions. 

Entity interface definitions are the physical characteristics of the entity in the database. 

## Fields

  * Template [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Character Set](CHARACTER_SET.md "Character set used for storing the entity in the database.")

  * Wide Character Behavior

  * [Identification Type / FID Type](ID_TYPE.md "Method used to identify the beginning of an included entity.")

  * [Entity Identifier](ENTITY_IDENTIFIER.md "ASCII string that marks the beginning of an included entity.")

  * [First Occurrence Identifier](FIRST_OCCURRENCE_ID.md "ASCII string which marks the beginning of the first occurrence of an included entity.")

  * [Next Occurrence Identifier](NEXT_OCCURRENCE_ID.md "ASCII string that marks the beginning of all subsequent occurrences of an included entity.")

  * Fixed Length of Entity

  * Fixed Length of Occurrence

## How to

[Defining Component Templates](Define_a_component_template.md "Defining component templates is the same as defining components of the same type, except that you can define generic entities and fields.")

**Related Information**  

[Templates](templates.md "Templates are development objects that make it possible to reuse and dynamically inherit object properties and code. This can speed application development and simplify component maintenance. Templates also make it possible to apply standards and guidelines and to implement generic presentation and behavior definitions.")

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")