[📋 Table of Contents](../toc.md)

---

# $dbgString

Get a string that represents the Struct or Struct collection, including annotations.

StructVariable->$dbgString

## Return Values

Returns a string that can be used for debugging.

Table 1. Values of $procerror Commonly Returned Following Struct Functions Value  |  Error Constant |  Meaning   
---|---|---  
-84 |  UACTERR_NO_OBJECT |  StructVariable refers to zero Structs  
-1151 |  USTRUCTERR_NO_COMMON_CHARACTERISTICS |  Collection of Structs that do not share a common parent or the specified characteristic  
-1157 |  USTRUCTERR_ILLEGAL_MEMBER_TYPE |  Not a valid Struct member type  
  
## Description

Use $dbgString when you need to verify the structure and annotations of a Struct.

![Note icon](../images/note_icon.gif)Note: If you do not need to see the annotations, use the Struct function $dbgStringPlain.

$dbgString is intended for use during development, to visually represent and format the contents of a struct variable. It can be used to display the Struct as string, for example, in the message frame. 

![Note icon](../images/note_icon.gif)Note: It is not intended to be a serialized form of the Struct. It is not possible to recreate a Struct from a string that was created this way.

The returned string shows a nested structure that includes both the normal Struct and the $tags Structs:

  * The name of the Struct is printed on the first line between square brackets, with proper indentation. 

  * A Struct leaf is followed by an equal sign (=) and its value.

  * String values are in double quotes.

  * All other data types (numeric/float, date, raw, and so on) are displayed without quotes

  * A node with no members and no value is considered to hold an empty string

  * If annotations exist, the $tags Struct is displayed as the first Struct under a node; it precedes the member list. 

## Example: Uniface Component Struct

For example, given the following component structure:

Figure 1. Component Structure  
![simple component structure](../images/cmpToStructStructure.png)

And the following data:

Figure 2. Runtime Data  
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
![Callout number 7](../images/zzCallout7.png)|  Scalar struct. For more information, see Struct Leaves.  
  
Table 2. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

[$dbgStringPlain](dbgStringPlain.md "Get a string that represents the Struct or Struct collection, without the annotations \($tags\).")