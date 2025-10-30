[📋 Table of Contents](../toc.md)

---

# Define Field Interface Template

Create a field interface template for use in field interface definitions, which specify the physical characteristics of a field in the database. 

## Fields

  * Template [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Shorthand](SHORTHAND.md "Displays the shorthand codes defined for the template. This is a read-only field.")

  * [Data Packing](DATA_PACKING.md "Data packing code for the field.")

  * [Fixed Length of Field](FIXED_LENGTH_OF_FIELD.md "Physical length of the field in the database in characters.")

  * Data Type

## How to

[Defining Field Interface Templates](definingFieldInterfaceTemplates.md "A field interface template is a named collection of values for a field interface, which defines the physical storage format of the field in the database.")

**Related Information**  

[Field Interface Definitions](fieldInterfaceDefinitions.md "In field interface definitions, you can specify the data types, packing codes, variable-length techniques, and shorthand codes.")

[Data Storage](Storage1.md "Field interface definitions determine how data is stored in a specific DBMS storage format, and how Uniface deals with the data when it is retrieved. The definitions specify the Uniface data type and packing codes, which are mapped by the DBMS connector to the DBMS data type, known as a storage format.")

[Defining Modeled Fields](Define_a_field_within_an_application_model.md "Fields belong to entities, so an entity must be defined before you can define its fields.")