[📋 Table of Contents](../toc.md)

---

# DTD Default Mapping

Define a default mapping between element names in the DTD and Uniface field and entity names. 

The Proc statements xmlload and xmlsave use the default mapping when the statements are invoked with the /incldefmap switch. 

xmlsave and xmlload can alternatively use, ignore, or over-ride this default mapping. 

## Fields

[DTD Item Name](DTD_Item_Name_2.md "Enter the name of an element in the DTD.")[Uniface Name](UNIFACE_Name.md "Name of an entity, field or FieldName . EntityName combination.")

## How to

[Defining DTD Mappings](Define_a_default_mapping_for_a_DTD.md "Define DTD mapping lists when you need to pass information via XML streams. You can define default mappings for a model and local mappings for specific components or operations.")

**Related Information**  

[Mapping Between Uniface and XML Streams](Default_DTD_mapping_and_mapping_defined_on_a_component.md "Uniface field and entity names can be mapped to elements in XML streams. This enables Uniface to transport values between XML streams and component fields. Default mappings can be defined for the application model and local mappings can be made for component data.")