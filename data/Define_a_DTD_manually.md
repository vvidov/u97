[📋 Table of Contents](../toc.md)

---

# Manually Defining DTDs

Use the DTD Editor to define DTDs. Uniface uses DTDs to read and write XML streams.

To define a DTD manually:

  1. Define the root element as follows: 

<!ELEMENT RootName (OuterEntity{MultiplicityOperator})>

For details, see Uniface-Compliant Element Declarations

All XML streams have a root node, which encloses all the other elements in the stream. The definition of the root element is always the first definition in the DTD. 

At this stage, your DTD should look similar to the following: 
         
         <!ELEMENT ROOT (myentity*)>

The DTD defines the root element ROOT, which has one child element myentity. 

  2. Define elements for each of the Uniface entities in the XML stream (the EntityDefs). 

To do this, declare an element containing elements that represent the fields and inner entities of the entity. Define each entity as follows:

<!ELEMENT EntityName ({InnerEntity1{MultiplicityOperator} | FieldName1}{, InnerEntity2{MultiplicityOperator} | FieldName2}...{, InnerEntityn{MultiplicityOperator} | FieldNamen})>

     * EntityNameis the name of the element mapped to the Uniface entity.

     * InnerEntityis the name of an element mapped to an inner entity.

     * FieldNameis the name an element mapped to a field of the Uniface entity.

At this stage, your DTD should look similar to the following: 
    
    <!ELEMENT ROOT (myentity*)>
    <!ELEMENT myentity (field1, field2, field3, innerentity)>
    <!ELEMENT innerentity (fielda, fieldb, fieldc)>

The DTD defines elements for two entities, myentity and innerentity, and declares elements for their fields. 

  3. Define elements for all the fields of the entities in your DTDs. Define each field as follows:

<!ELEMENT FieldName (#PCDATA)>

_FieldName_ is the name of an element representing a field. _FieldName_ must be specified in the declaration of an entity element.

At this stage, your DTD should look similar to the following: 
         
         <!ELEMENT ROOT (myentity*)>
         <!ELEMENT myentity (field1, field2, field3, innerentity)>
         <!ELEMENT innerentity (fielda, fieldb, fieldc)>
         <!ELEMENT field1 (#PCDATA)>
         <!ELEMENT field2 (#PCDATA)>
         <!ELEMENT field3 (#PCDATA)>
         <!ELEMENT fielda (#PCDATA)>
         <!ELEMENT fieldb (#PCDATA)>
         <!ELEMENT fieldc (#PCDATA)>

The DTD defines elements for the fields of myentity and innerentity. Note that the only difference between field definitions is the element name. 

  4. Define attributes for the elements you declared in steps 2 and 3.

For details, see [Uniface-Compliant Attribute Declarations](Attribute_declarations.md "Uniface supports a subset of the attribute declarations that are available in the XML standard, namely declarations for attributes for processing information, and declarations for namespaces.").

At this stage, your DTD should look similar to the following (all attributes have been declared): 
         
         <!ELEMENT ROOT (myentity*)>
         <!ELEMENT myentity (field1, field2, field3, innerentity)>
         <!ELEMENT innerentity (fielda, fieldb, fieldc)>
         <!ELEMENT field1 (#PCDATA)>
         <!ELEMENT field2 (#PCDATA)>
         <!ELEMENT field3 (#PCDATA)>
         <!ELEMENT fielda (#PCDATA)>
         <!ELEMENT fieldb (#PCDATA)>
         <!ELEMENT fieldc (#PCDATA)>
         <!ATTLIST myentity id CDATA #REQUIRED>
         <!ATTLIST innerentity id CDATA #REQUIRED>
         <!ATTLIST myentity crc CDATA #REQUIRED>
         <!ATTLIST innerentity crc CDATA #REQUIRED>
         <!ATTLIST myentity status CDATA #REQUIRED>
         <!ATTLIST innerentity status CDATA #REQUIRED>
         <!ATTLIST myentity valerr CDATA #IMPLIED>
         <!ATTLIST innerentity valerr CDATA #IMPLIED>
         <!ATTLIST field1 valerr CDATA #IMPLIED>
         <!ATTLIST field2 valerr CDATA #IMPLIED>
         <!ATTLIST field3 valerr CDATA #IMPLIED>
         <!ATTLIST fielda valerr CDATA #IMPLIED>
         <!ATTLIST fieldb valerr CDATA #IMPLIED>
         <!ATTLIST fieldc valerr CDATA #IMPLIED>

This DTD uses the processing information attributes required by Uniface for disconnected record sets. 

  5. Define a default mapping between elements defined in the DTD and Uniface fields and entities.

  6. Choose File ► Validate to validate the DTD.

  7. Choose File ► Save, or File ► Compile DTD.

**Related Information**  

Uniface DTDs

Disconnected Record Sets

Examples of DTDs and XML Streams