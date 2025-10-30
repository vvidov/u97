[📋 Table of Contents](../toc.md)

---

# Define Entity Interface

Use this form to define the entity interface definitions for an entity. 

An entity interface defines the physical characteristics of the entity in the database. It is only necessary to define these definitions if you want to change the default characteristics.

## Fields

  * [Character Set](CHARACTER_SET.md "Character set used for storing the entity in the database.")

  * Wide Character Behavior

  * [Fixed Length of Entity](UUEINT30FIXED_LENGTH_OF_ENTITY.md "Physical size of the entity, in characters.")

  * [Fixed Length of Occurrence](UUEINT30FIXED_LENGTH_OF_OCCURRENCE.md "Number of characters allocated to each occurrence of the entity.")

  * [Identification Type / FID Type](ID_TYPE.md "Method used to identify the beginning of an included entity.")

  * [Entity Identifier](ENTITY_IDENTIFIER.md "ASCII string that marks the beginning of an included entity.")

  * [First Occurrence Identifier](FIRST_OCCURRENCE_ID.md "ASCII string which marks the beginning of the first occurrence of an included entity.")

  * [Next Occurrence Identifier](NEXT_OCCURRENCE_ID.md "ASCII string that marks the beginning of all subsequent occurrences of an included entity.")

## How to

[Defining Modeled Entities](Define_an_entity_within_an_application_model.md "Use the Model Editor to define entities in the model.")

**Related Information**  

[Entity Interfaces](entityInterfaces.md "An entity interface defines the physical storage format of an entity in a database.")