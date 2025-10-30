[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.06

Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.

Table 1. What's New in 9.6.06 Description |  More Information  
---|---  
It is now possible to use Structs for disconnected record sets.  componentToStruct features new switches (/notags, /reconnectTags, and /firetriggers) that enable you to fine-tune the tags that are generated and to fire pre- and post-processing triggers.  structToComponent now recognizes occurrence metadata tags, and the new /firetriggers switch enables you to fire pre- and post-processing triggers.  The reconnect and retrieve/reconnect commands can now reconnect data in Structs.  |  [Disconnected Record Sets](Disconnected_record_sets.md "Disconnected record sets provide a way for components to maintain and share data and its state \(such as whether the data has been modified\) even when a connection to a database is not available. They are typically used for communication between web components \(server pages and web services\) and are usually implemented as XML, JSON, or Uniface Structs.") [componentToStruct](componentToStruct.md "Place component data in a Struct.") and [structToComponent](structToComponent.md "Converts data from a Struct or collection of Structs into the entities and occurrences in the component.") [reconnect](reconnect.md "Reconnect data loaded from a disconnected record set \(XML, JSON, or Struct\) with the occurrences in a database or component.") and [retrieve/reconnect](retrieve_reconnect.md "Reconnect data loaded from a disconnected records set \(XML, JSON, or Struct\) with the occurrences in a database or component.")  
In addition to variables and parameters, non-database fields (Characteristics is set to Not in database) can also be used to reference Structs. |  [struct](DataTypeStruct.md "Uniface data type containing an ordered collection of references to one or more Struct nodes.")  
It is now possible to dynamically address entity and occurrence properties in Dynamic Server Pages using Proc and JavaScript. Entities and occurrences support the same properties as the AttributesOnly widget.  In Proc, you can use $entityproperties, $CurEntProperties, $occproperties to get and set their widget properties. In the JavaScript API, the uniface.Entity object now has the following members: 

  * getProperty
  * setProperty
  * getProperties
  * setProperties
  * clearProperty
  * clearProperties

|  [Entity Widget Properties](entityWidgetProperties.md "In Form and Dynamic Server Page components, you can manipulate the appearance of an entity or occurrence by setting its representation properties, even if there is no entity widget explicitly available.") [AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.") [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity."), [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity."), and [$occproperties](occproperties.md "Return or set the properties of an occurrence.") [uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")  
|    
Other Changes  
Samples of working Uniface functionality are now available on uniface.info/samples. They are no longer delivered in the Uniface installation. |   
  
**Changes in Other Versions**  

What's New in Uniface 9.6.07

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")