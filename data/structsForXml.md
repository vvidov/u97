[📋 Table of Contents](../toc.md)

---

# Structs for XML Data

You can use the Proc instructions xmlToStruct and structToXml to convert complex data from and to XML.

XML can be much more complex than Uniface component data because it supports unlimited levels of nesting. It also has data types that are not recognized by Uniface, and doctype declarations and schemas which define the structure but are not actually required in the Struct itself. 

For example, XML comments, DOCTYPE declaration, and namespace declarations are usually ignored when converting to Structs (although they can be included if required). If you are converting from a Struct to XML, and you need these XML constructs in the output, you need to explicitly define them.

A basic Struct that represents XML data has the following structure:

Figure 1. Simple XML Structure  
![Simple XML Structure](../images/XmlSimpleStructNoSchema.png) ![Callout number 1](../images/zzCallout1.png)|  Top-level Struct for the document; can optionally have attributes for an XML declaration.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Named Struct node with element name  
![Callout number 3](../images/zzCallout3.png)|  Named Struct with attribute name; attribute Structs must precede any child elements  
![Callout number 4](../images/zzCallout4.png)|  Named Struct leaf with element name  
![Callout number 5](../images/zzCallout5.png)|  Named Struct with application name  
  
Each XML Struct must have an xmlClass annotation. This determines what type of XML construct the Struct represents. 

## Example: String Returned for an XML Struct

For example, given the following XML code:

     <div class="note">Text can be <b>bold</b> or <em>italic</em></div>

The Struct function $dbgstring returns a formatted string that represents the Struct:

    []  ![Reference to callout number 1](../images/zzCallout1.png)
      [div]  ![Reference to callout number 2](../images/zzCallout2.png)
        [$tags]  ![Reference to callout number 3](../images/zzCallout3.png)
          [xmlClass] = element  ![Reference to callout number 4](../images/zzCallout4.png)
        [class] = note ![Reference to callout number 5](../images/zzCallout5.png)
          [$tags]
            [xmlClass] = attribute  ![Reference to callout number 6](../images/zzCallout6.png)
        [] = Text can be  ![Reference to callout number 7](../images/zzCallout7.png)
        [b] = bold  ![Reference to callout number 5](../images/zzCallout5.png)
          [$tags]
            [xmlClass] = element ![Reference to callout number 4](../images/zzCallout4.png)
        [] = or  ![Reference to callout number 7](../images/zzCallout7.png)
        [em] = italic  ![Reference to callout number 5](../images/zzCallout5.png)
          [$tags]
            [xmlClass] = element

![Callout number 1](../images/zzCallout1.png)|  Top-level Struct.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Struct node.  
![Callout number 3](../images/zzCallout3.png)|  $tags Struct containing annotations for the member.  
![Callout number 4](../images/zzCallout4.png)|  xmlClass shows that the member represents an XML element.  
![Callout number 5](../images/zzCallout5.png)|  Struct leaf, with its value being the only member.   
![Callout number 6](../images/zzCallout6.png)|  xmlClass shows that the member represents an XML attribute.  
![Callout number 7](../images/zzCallout7.png)|  Scalar struct. For more information, see [Struct Leaves](structLeaves.md "A Struct leaf is a Struct member that has no value, or only a single scalar value. However, adding another value \(member\) to a Struct leaf implicitly changes it to a nested Struct. The value of the former leaf is now held in a nameless Struct, known as a scalar Struct, and the nested Struct has a mixed data structure that may require special handling.").  
  
**Subtopics**

  * Struct Annotations for XML  
When converting between XML and Structs using xmlToStruct or structToXml, you can set and retrieve annotations that provide information that guides the conversion (or reverse conversion).

**Related Information**  

Structs

Struct Annotations for XML

[Struct Functions](StructFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Struct members.")

XML Constructs

xmlToStruct

structToXml