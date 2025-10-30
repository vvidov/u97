[📋 Table of Contents](../toc.md)

---

# Structs for Uniface Component Data

You can use the Proc instructions componentToStruct and structToComponent to convert complex data from and to Uniface components.

For example, Structs can be used to hold disconnected record sets, providing an alternative to the use of XML. For more information, see Using Structs for Disconnected Record Sets.

A Struct that represents the data in a Uniface component has the following structure:

Figure 1. Component Structure  
![Structure of Component Data Struct](../images/ComponentStruct.png)

![Callout number 1](../images/zzCallout1.png)|  Named top-level Struct with the name of the component  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Named Struct nodes for each entity in the component structure  
![Callout number 3](../images/zzCallout3.png)|  Named Struct node with the fixed name OCC for each occurrence in an entity  
![Callout number 4](../images/zzCallout4.png)|  Named Struct leaf with the name of the field  
![Callout number 5](../images/zzCallout5.png)|  Named Struct nodes for each entity that is a child of an occurrence.   
  
Entity and field names may be partially qualified (FIELDNAME.ENTNAME) or fully qualified (ENTITY.MODEL for an entity or FIELD.ENTITY.MODEL for a field). Field names can normally be unqualified, as they are implicitly qualified by the location within the context of an entity. 

In case of ambiguitiy (identical names of a field and an entity drawn on the same level), names must be fully qualified, or tags can be used to specify the type of the object. For each Struct member, the u_type annotation defines the type of Uniface object that the Struct represents: component, entity, occurrence or field

When converting to Structs, componentToStruct automatically provides the u_type annotation. When converting from Structs (structToComponent), the outcome may be undefined if the Struct name matches more than one field or entity.

## Example: Uniface Component Struct

For example, given the following component structure:

Figure 2. Component Structure  
![simple component structure](../images/cmpToStructStructure.png)

And the following data:

Figure 3. Runtime Data  
![runtime form with data](../images/cmpToStructData.png)

The Struct function $dbgstring returns a formatted string that represents the Struct:

     [DATA_FRM]  ![Reference to callout number 1](../images/zzCallout1.png)
      [$tags]  ![Reference to callout number 2](../images/zzCallout2.png)
        [u_type] = "component"  ![Reference to callout number 3](../images/zzCallout3.png)
      [NM_ENTITY.NM]  ![Reference to callout number 4](../images/zzCallout4.png)
        [$tags]
          [u_type] = "entity"
        [OCC]  ![Reference to callout number 5](../images/zzCallout5.png)
          [$tags]
            [u_type] = "occurrence"
          [FIELD1] = "Text can be bold or italic"  ![Reference to callout number 6](../images/zzCallout6.png)
            [$tags]
              [u_type] = "field"
          [FIELD2] = "but not in all widgets."
            [$tags]
              [u_type] = "field"

![Callout number 1](../images/zzCallout1.png)|  Named top-level Struct with name of component  
---|---  
![Callout number 2](../images/zzCallout2.png)|  $tags Struct containing annotations for the member  
![Callout number 3](../images/zzCallout3.png)|  u_type annotation indicates the component object that the Struct member represents  
![Callout number 4](../images/zzCallout4.png)|  Named Struct node for entity  
![Callout number 5](../images/zzCallout5.png)|  Struct node for occurrence. The name is fixed to OCC  
![Callout number 6](../images/zzCallout6.png)|  Struct leaf for field  
  
**Subtopics**

  * [Struct Annotations for Uniface Component Data](structComponentAnnotations.md)  
When converting between Uniface components and Structs using componentToStruct and structToComponent, you can set and retrieve annotations that provide information about the type of Uniface object and reconnect processing information for occurrences. 
  * Using Structs for Disconnected Record Sets  
Structs can be used to hold disconnected record sets, providing an alternative to the use of XML. 

**Related Information**  

Structs

[Struct Annotations](structAnnotations.md "Struct annotations are descriptive data elements \(also known as tags\) that are used to correctly interpret data in Struts and convert data to and from Uniface component data, XML, and JSON.")

[Struct Functions](StructFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Struct members.")

[componentToStruct](componentToStruct.md "Place component data in a Struct.")

structToComponent