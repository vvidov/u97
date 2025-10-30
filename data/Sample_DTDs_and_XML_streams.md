[📋 Table of Contents](../toc.md)

---

# Examples of DTDs and XML Streams

## Example: A basic DTD and XML stream

The DTD described here is a highly simplified sample that lacks processing information attributes and namespace declarations. Processing information attributes are required to reconnect disconnected record sets to existing data for processing or storage in a database. Namespace declarations are not required, but are a good practice for ensuring that your elements names are unique in an XML stream. 

The DTD defines an XML stream for a single outer occurrence of country data, with zero, one, or many occurrences of state (province) data. Due to the lack of processing information, an XML stream based on this DTD is not suitable for disconnected record sets, but is a suitable for static data that is not maintained. 

The following DTD example is based on a more sophisticated DTD, described in the example [DTD and XML stream for country and state data](Sample_DTDs_and_XML_streams_02DBAFE7286E15346BEDC4883F85CE92.html#concept_02DBAFE7286E15346BEDC4883F85CE92__example_A7A24016A444481499145C0FD1ABB171). 

     <!ELEMENT Root (Country)>
    <!ELEMENT Country (Country:Country_Id, State*,
    Country:Code, Country:Name, Country:Has_State)>
    <!ELEMENT Country:Country_Id (#PCDATA)>
    <!ELEMENT State (State:State_Id, State:Country_Id,
    State:Code, State:Name)>
    <!ELEMENT State:State_Id (#PCDATA)>
    <!ELEMENT State:Country_Id (#PCDATA)>
    <!ELEMENT State:Code (#PCDATA)>
    <!ELEMENT State:Name (#PCDATA)>
    <!ELEMENT Country:Code (#PCDATA)>
    <!ELEMENT Country:Name (#PCDATA)>
    <!ELEMENT Country:Has_State (#PCDATA)>

**An XML stream generated using this DTD**

The following XML stream is generated from the same data as the XML stream in the example DTD and XML stream for country and state data. The differences between these streams is due to the differences in the DTDs. 

The DTD declares that the Root element contains a single occurrence of Country, so the XML stream generated using this DTD only contains one occurrence of Country. 

     <?xml version="1.0"?>
    <Root>
    <Country>
    <Country:Country_Id>7Z9RN42HWF3H</Country:Country_Id>
    <State>
    <State:State_Id>7Z9RNICU20O9</State:State_Id>
    <State:Country_Id>7Z9RN42HWF3H</State:Country_Id>
    <State:Code>GAU</State:Code>
    <State:Name>Gauteng</State:Name>
    </State>
    <State>
    <State:State_Id>7Z9RNICU25M2</State:State_Id>
    <State:Country_Id>7Z9RN42HWF3H</State:Country_Id>
    <State:Code>MPU</State:Code>
    <State:Name>Mpumalanga</State:Name>
    </State>
    <Country:Code>ZA</Country:Code>
    <Country:Name>South Africa</Country:Name>
    <Country:Has_State>T</Country:Has_State>
    </Country>
    </Root>

## Example: DTD and XML stream for country and state data

The following DTD defines an XML stream for country and state data. Each country can have zero, one or many states (provinces). The DTD includes a default mapping to two entities, COUNTRY.ORD and STATE.ORD. 

The DTD uses namespaces to ensure that element names are unique, and uses the processing information attributes provided by Uniface for all elements in the XML stream. Using this DTD, data can be sent to components as a disconected record set, and then reconnected to existing records for processing or storage. 

     <!ELEMENT Root (Country*)>
    <!ELEMENT Country (Country:Country_Id, State*, Country:Code, Country:Name, Country:Has_State)>
    <!ATTLIST Country id CDATA #REQUIRED>
    <!ATTLIST Country crc CDATA #REQUIRED>
    <!ATTLIST Country status CDATA #REQUIRED>
    <!ATTLIST Country valerr CDATA #IMPLIED>
    <!ATTLIST Country xmlns:Country CDATA #FIXED "
    <!ELEMENT Country:Country_Id (#PCDATA)>
    <!ATTLIST Country:Country_Id valerr CDATA #IMPLIED>
    
    <!ELEMENT State (State:State_Id, State:Country_Id, State:Code, State:Name)>
    <!ATTLIST State id CDATA #REQUIRED>
    <!ATTLIST State crc CDATA #REQUIRED>
    <!ATTLIST State status CDATA #REQUIRED>
    <!ATTLIST State valerr CDATA #IMPLIED>
    <!ATTLIST State xmlns:State CDATA #FIXED "
    <!ELEMENT State:State_Id (#PCDATA)>
    <!ATTLIST State:State_Id valerr CDATA #IMPLIED>
    <!ELEMENT State:Country_Id (#PCDATA)>
    <!ATTLIST State:Country_Id valerr CDATA #IMPLIED>
    <!ELEMENT State:Code (#PCDATA)>
    <!ATTLIST State:Code valerr CDATA #IMPLIED>
    <!ELEMENT State:Name (#PCDATA)>
    <!ATTLIST State:Name valerr CDATA #IMPLIED>
    
    <!ELEMENT Country:Code (#PCDATA)>
    <!ATTLIST Country:Code valerr CDATA #IMPLIED>
    <!ELEMENT Country:Name (#PCDATA)>
    <!ATTLIST Country:Name valerr CDATA #IMPLIED>
    <!ELEMENT Country:Has_State (#PCDATA)>
    <!ATTLIST Country:Has_State valerr CDATA #IMPLIED>

**Default mapping**

The default mapping for this DTD maps the XML elements to COUNTRY and STATE entities in the ORD application model. 

Figure 1. Sample Default Mapping  
![Defining Mappings](../images/ExampleDtdMapping.png)

**An XML stream generated using this DTD**

The following XML stream was generated using this DTD. For an example of a different XML stream generated from the same data, see [Unique element names and namespaces](Sample_DTDs_and_XML_streams_02DBAFE7286E15346BEDC4883F85CE92.html#concept_02DBAFE7286E15346BEDC4883F85CE92__example_50062F82A8C446A0BBC1306229209B1B). 

     <?xml version="1.0"?>
    <Root>
    <Country xmlns:Country="
    id="fS9JQzdaOVJONDJIV0YzSA=="
    crc="E343DACC" status="est">
    <Country:Country_Id>7Z9RN42HWF3H</Country:Country_Id>
    <State xmlns:State="
    id="fS9JQzdaOVJOSUNVMjBPOQ=="
    crc="631C4F4B" status="est">
    <State:State_Id>7Z9RNICU20O9</State:State_Id>
    <State:Country_Id>7Z9RN42HWF3H</State:Country_Id>
    <State:Code>GAU</State:Code>
    <State:Name>Gauteng</State:Name>
    </State>
    <State xmlns:State="
    id="fS9JQzdaOVJOSUNVMjVNMg=="
    crc="8005F953" status="est">
    <State:State_Id>7Z9RNICU25M2</State:State_Id>
    <State:Country_Id>7Z9RN42HWF3H</State:Country_Id>
    <State:Code>MPU</State:Code>
    <State:Name>Mpumalanga</State:Name>
    </State>
    <Country:Code>ZA</Country:Code>
    <Country:Name>South Africa</Country:Name>
    <Country:Has_State>T</Country:Has_State>
    </Country>
    <Country xmlns:Country="
    id="fS9JQzdaOVJONDJIV0tOSQ=="
    crc="1AE5F06B" status="est">
    <Country:Country_Id>7Z9RN42HWKNI</Country:Country_Id>
    <State xmlns:State="
    id="fS9JQzdaOVJOSUNVMkRTSA=="
    crc="47FBA802" status="est">
    <State:State_Id>7Z9RNICU2DSH</State:State_Id>
    <State:Country_Id>7Z9RN42HWKNI</State:Country_Id>
    <State:Code>CH</State:Code>
    <State:Name>Chombe</State:Name>
    </State>
    <Country:Code>ZIM</Country:Code>
    <Country:Name>Zimbabwe</Country:Name>
    <Country:Has_State>T</Country:Has_State>
    </Country>
    </Root>

## Example: Element declarations for entities

The following DTD declares an entity COUNTRY with the fields: ID, CD, NM, and STATE. COUNTRY contains an inner entity, STATE, which has the following fields: ID, CD, and NM. The declaration takes place in the following steps: 

  * Declare the element as the child of an existing element. 

  * Define the content of the element. You must define all the elements that are allowed to occur within the start and end tags of the element. 

     <!ELEMENT Root (Country*)>
    <!ELEMENT Country (Country:Country_Id, State*, Country:Code, Country:Name,
    Country:Has_State)>
    <!ATTLIST Country id CDATA #REQUIRED>
    <!ATTLIST Country crc CDATA #REQUIRED>
    ...
    <!ELEMENT State (State:State_Id, State:Country_Id, State:Code, State:Name)>
    ...

![Note icon](../images/note_icon.gif)Note:  The DTD uses logical names for the fields and entities. For more information about the DTD in this example, including information about the mapping structure used for the COUNTRY and STATE entities, see the example "DTD and XML stream for country and state data". 

<!ELEMENT Root (Country*)>

This line declares that Country is the only child element of the root element, named Root. The * operator indicates that the Country element can occur zero, once, or many times in the stream. 

<!ELEMENT Country (Country:Country_Id, ... )>

This line declares the content of the Country element. 

It also declares that the State element is a child of Country. The * operator for State indicates that State elements can occur zero, once, or many times inside each Country element. 

![Note icon](../images/note_icon.gif)Note:  The names of the fields of Country are prefixed with Country: to ensure that the names of elements are unique in the DTD. 

<!ELEMENT State (State:State_Id, ... )>

This line declares the content of the State element. State does not have any inner entities, so the content of State is exclusively a list of elements representing the fields of State. 

## Example: Unique element names and namespaces

The names of all elements in an XML stream must be unique. For example, the entities STATE and COUNTRY both have an ID field. A different element must be used for ID.STATE and ID.COUNTRY, as shown in the DTD belowID.STATE is represented by State:State_Id, and ID.COUNTRY is represented by Country:Country_Id. 

For more information about the DTD used in this example, see the example [DTD and XML stream for country and state data](Sample_DTDs_and_XML_streams_02DBAFE7286E15346BEDC4883F85CE92.html#concept_02DBAFE7286E15346BEDC4883F85CE92__example_A7A24016A444481499145C0FD1ABB171). 

**Namespaces**

As an additional step to ensure that all element names are unique in the DTD, the elements representing fields are prefixed with the name of their parent element (that is, the name of the element representing their entity). 

You can use this naming convention informally, by defining the element names with an EntityName: prefix, or you can formally define the entity name prefix as a namespace using the syntax shown below. For more information about namespaces and the XML standard, see the World Wide Web Consortium. 

     <!ELEMENT Root (Country*)>
    <!ELEMENT Country (Country:Country_Id, State*, Country:Code, Country:Name, Country:Has_State)>
    <!ATTLIST Country id CDATA #REQUIRED>
    <!ATTLIST Country crc CDATA #REQUIRED>
    <!ATTLIST Country status CDATA #REQUIRED>
    <!ATTLIST Country valerr CDATA #IMPLIED>
    <!ATTLIST Country xmlns:Country CDATA #FIXED "
    <!ELEMENT Country:Country_Id (#PCDATA)>
    <!ATTLIST Country:Country_Id valerr CDATA #IMPLIED>
    
    <!ELEMENT State (State:State_Id, State:Country_Id, State:Code, State:Name)>
    <!ATTLIST State id CDATA #REQUIRED>
    <!ATTLIST State crc CDATA #REQUIRED>
    ...

## Example: DTDs and mapping

The following DTDs describe XML streams that can be used with the CAT.ART entity. 

Uniface can require additional information to map elements in a DTD to field and entity names, if the element names do not match qualified or unqualified field and entity names. This information is defined in a mapping list. 

CAT.ART

CAT.ART is an entity describing categories of products in a catalog. The entity has the following fields: 

  * IDA technical primary key 

For example, "qwERTy12345". 

  * CDA semantic candidate key 

For example, "MSCPUMPS". 

  * DESCRA description field 

For example, Multi-speed centrifugal pumps and water extraction systems 

BASICDTD.ART

This DTD has been generated by the DTD Wizard in the Development Environment. 

No mapping is required between the DTD and the fields of CAT.ART because the element names match field and entity names. 

     <!ELEMENT BASICDTD (CAT*)>
    <!ELEMENT CAT (ID, CD, DESCR)>
    <!ATTLIST CAT id CDATA #REQUIRED>
    <!ATTLIST CAT crc CDATA #REQUIRED>
    <!ATTLIST CAT status CDATA #REQUIRED>
    <!ATTLIST CAT valerr CDATA #IMPLIED>
    <!ELEMENT ID (#PCDATA)>
    <!ATTLIST ID valerr CDATA #IMPLIED>
    <!ELEMENT CD (#PCDATA)>
    <!ATTLIST CD valerr CDATA #IMPLIED>
    <!ELEMENT DESCR (#PCDATA)>
    <!ATTLIST DESCR valerr CDATA #IMPLIED>

BASIC_NO_ATTSDTD.ART

If the CAT.ART entity is read only (for example, the entity is set to No Updates in the application model), there is no need to include any of the Uniface-generated attributes with the XML stream. In this case, the BASIC_NO_ATTSDTD.ART DTD could be used: 

     <!ELEMENT BASIC_NO_ATTSDTD (CAT*)>
    <!ELEMENT CAT (ID, CD, DESCR)>
    <!ELEMENT ID (#PCDATA)>
    <!ELEMENT CD (#PCDATA)>
    <!ELEMENT DESCR (#PCDATA)>

RENAMEDDTD.ART

All the elements in this DTD have been renamed. This can be done to enhance the readability of the DTD, or to separate the DTD from component field and entity names. 

     <!ELEMENT RENAMEDDTD (category*)>
    <!ELEMENT category (category_id, category_code, description)>
    <!ATTLIST category id CDATA #REQUIRED>
    <!ATTLIST category crc CDATA #REQUIRED>
    <!ATTLIST category status CDATA #REQUIRED>
    <!ATTLIST category valerr CDATA #IMPLIED>
    <!ELEMENT category_id (#PCDATA)>
    <!ATTLIST category_id valerr CDATA #IMPLIED>
    <!ELEMENT category_code (#PCDATA)>
    <!ATTLIST category_code valerr CDATA #IMPLIED>
    <!ELEMENT description (#PCDATA)>
    <!ATTLIST description valerr CDATA #IMPLIED>

Mapping is required between elements in this DTD and the fields of CAT.ART because the element names do not match the field names: 

     $MAPPING$ = "category=CAT.ART;category_id=ID.CAT;
    category_code=CD.CAT;description=DESCR.CAT"

This mapping can be used as follows: 

     xmlload XML_PARAMETER, "DTD:RENAMEDDTD.ART", $MAPPING$

CAT.PRODUCTS

CAT.PRODUCTS is an entity in another application model with the same purpose as CAT.ART. CAT.PRODUCTS has the following fields: 

  * PKThe technical primary key 

  * IDThe category code 

  * CAT_TEXTA description field 

  * CAT_ICONA small icon used to identify a category 

![Note icon](../images/note_icon.gif)Note:  If a component containing CAT.PRODUCTS received an XML stream using the BASICDTD.ART DTD, the ID element would be incorrectly mapped to ID.CAT. No other data would be loaded from the XML stream. 

To correctly retrieve the data from an XML stream that uses BASICDTD.ART, define a mapping of XML element names to the entity and field names: 

     $MAPPING$ = "CAT=CAT.PRODUCTS;ID=PK;CD=ID;DESCR=CAT_TEXT"

This mapping can be used as follows: 

     xmlload XML_PARAMETER, "DTD:BASICDTD.ART", $MAPPING$

**Related Information**  

XML Streams