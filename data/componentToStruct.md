[📋 Table of Contents](../toc.md)

---

# componentToStruct

Place component data in a Struct.

componentToStruct {/mod} {/one} {/reconnecttags} {/firetriggers} StructTarget {, EntityName}

componentToStruct /mod /reconnecttags /firetriggers vStruct, EMPLOYEE.ORG

## Switches

  * /modincludes only modified occurrences, and their ancestors (parent, grandparent etc.). Ancestors are included to provide context for the modified Structs.

  * /oneincludes only the current occurrence of the named entity. This switch only affects the named entity; for inner occurrences, all occurrences are always included. If no entity is specified the switch has no effect. 

  * /reconnecttagsadds tags reconnect processing tags to occurrence members (the u_type=occurrence annotation must be present), and includes occurrences marked as deleted in the Struct. 

If omitted, these tags are not generated and occurrences marked as deleted are not included in the generated Struct. 

  * /firetriggerscauses the Pre Save Occurrence and Post Save Occurrence triggers to be fired. These triggers can be used to provide additional processing, for example when preparing data to be loaded and reconnected into a component that contains data.

## Parameters

  * StructTargetvariable, parameter, or non-database field of type struct or any to hold the returned output 

  * EntityNamevariable or parameter specifying an entity name (should be of type String or type Any). This parameter is optional. If specified the conversion is executed starting at the specified entity; this is not necessarily a top level entity. When no EntityName is specified, conversion starts at component level; the top level Struct has the name of the component, and it includes all top level entities of the component as members. 

## Return Values

Table 1. Values Commonly Returned in $status after componentToStruct Value  |  Meaning   
---|---  
0 |  Struct successfully created.  
< 0 |  An error occurred. $procerror contains the exact error.   
-1102 |  Entity not valid if a non existing entity is specified as the second parameter.  
  
## Use

Allowed in all Uniface component types.

## Description

The componentToStruct statement writes all occurrences in the component instance (connected or disconnected) to a Struct. The Struct is built from the complete hitlist, including occurrences currently marked for deletion. 

Occurrences and fields are selected from the data based on the switches specified in the componentToStruct command. If no switches are used, the Struct is built from the complete hitlist.

![Note icon](../images/note_icon.gif)Note: Only fields of type database or non-database are written to the Struct. Boilerplate fields and control fields are skipped when using componentToStruct.

## Conversion

During conversion componentToStruct converts Uniface objects to Struct nodes: 

Table 2. Component to Struct Conversion  Uniface Object |  Struct   
---|---  
Component  |  Named Struct, with the name of the component. This node is not created if EntityName is specified.  
Entity |  Named Struct, with name of fully qualified entity  
Occurrence |  Named Struct ,with name OCC  
Field |  Named Struct, with name of field  
  
For more information, see Structs for Uniface Component Data.

## Struct Annotations

By default, componentToStruct generates a u_type annotation for each Uniface object in the component. When the /reconnecttags switch is used, it also adds annotations for reconnect attributes. 

Annotations can be accessed using $tags. For example, in the following code, vType contains the object type of the first member of the Struct:

     componentToStruct MyStruct
    vType = MyStruct->*{1}->$tags->u_type

Table 3. Annotation Tags for Uniface Component-Struct Conversions  Tag  |  Values  |  Comments  
---|---|---  
u_type |    
"component"  
"entity"  
"occurrence"  
"field"  
   |  Each node in a component Struct has a u_type annotation that indicates the object type.  
For nodes that have the tag u_type="occurrence", the following tags are also supported. These can be used if you are using the Struct to manipulate data prior to a reconnecting the data to its source. For more information, see [Table 1. Modification Status of Disconnected Occurrences](Reconnect_process_6CB51EF023DE80C1707D155F2971C86A.html#concept_6CB51EF023DE80C1707D155F2971C86A__table_8196138AD1E5407798CD27CF4E400B65).   
u_id |  "OccID" |  The occurrence ID is used  
u_crc |  "CheckSum" |  CRC checksum of the occurrence  
u_status |    
"est" (exists in DB)  
"mod" (modified)  
"new" (new)  
"del" (delete)  
   |  Modification status of the occurrence.   
  
## Triggers Fired by componentToStruct/firetriggers

The componentToStruct statement only fires triggers if the /firetriggers switch is specified.

  * Pre Save Occurrencefired immediately before a Struct member is generated for an occurrence. For example, you could use this trigger to exclude an occurrence, or calculate the value for a derived field. 

  * Post Save Occurrencefired immediately after a Struct member is generated for an occurrence. 

## Example: Converting a Component Structure to a Struct

The component structure of the CMP2STRCT component includes an ORDER entity and its ORDERLINEs: 

Figure 1. Component Structure  
![Component Structure showing Order with nested Orderline](../images/cmpToStructStructureSales.png)

The following code in the Execute trigger, converts only the current occurrence of ORDER.SALES to a Struct

     ; Execute trigger
    ; component variable $struct$ is struct
    retrieve 
    componentToStruct/one $struct$, "ORDER.SALES"  ![Reference to callout number 1](../images/zzCallout1.png)
    OUTPUT = $struct$->$dbgstring  ![Reference to callout number 2](../images/zzCallout2.png)
    edit

![Callout number 1](../images/zzCallout1.png)|  Specifying the /one switch and the specific entity results in a Struct whose top-level Struct represents an entity, not the component. Although only one ORDER entity occurrence is included in the Struct, all ORDERLINE occurrences for the ORDER occurrence are included.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The $dbgString Struct function returns a representation of the Struct, which is displayed in the OUTPUT field:  
  
Figure 2. CMP2STRUCT Component  
![CMP2STRUCT Form](../images/cmp2struct_runtime_form.png)

     [ORDER.SALES]
      [$tags]
        [u_type] = "entity"
      [OCC]
        [$tags]
          [u_type] = "occurrence"
        [ORDER_ID] = "23"
          [$tags]
            [u_type] = "field"
        [DATE] = "20101201"
          [$tags]
            [u_type] = "field"
        [STATUS] = "02"
          [$tags]
            [u_type] = "field"
        [ORDERLINE.SALES]
          [$tags]
            [u_type] = "entity"
          [OCC]
            [$tags]
              [u_type] = "occurrence"
            [LINE_ID] = "1"
              [$tags]
                [u_type] = "field"
            [ITEM_NAME] = "tulips"
              [$tags]
                [u_type] = "field"
            [UNIT_PRICE] = "2.22"
              [$tags]
                [u_type] = "field"
            [QUANTITY] = "7"
              [$tags]
                [u_type] = "field"
            [ORDER_ID] = "23"      ![Reference to callout number 1](../images/zzCallout1.png) 
              [$tags]
                [u_type] = "field"
          [OCC]
            [$tags]
              [u_type] = "occurrence"
            [LINE_ID] = "3"
              [$tags]
                [u_type] = "field"
            [ITEM_NAME] = "roses"
              [$tags]
                [u_type] = "field"
            [UNIT_PRICE] = "4.45"
              [$tags]
                [u_type] = "field"
            [QUANTITY] = "5"
              [$tags]
                [u_type] = "field"
            [ORDER_ID] = "23"      ![Reference to callout number 1](../images/zzCallout1.png)
              [$tags]
                [u_type] = "field"
    ...

![Callout number 1](../images/zzCallout1.png)|  Notice that the ORDER_ID field, which is used for the foreign key, is included, although it is not explicitly present in the component structure.  
---|---  
  
Table 4. History Version |  Change  
---|---  
9.5.01 |  Introduced  
9.6.05 X501 |  Added /reconnecttags and /firetriggers  

**Related Information**  

Structs for Uniface Component Data

Transforming Complex Data Using Structs

structToComponent