[📋 Table of Contents](../toc.md)

---

# Struct Annotations for Uniface Component Data

When converting between Uniface components and Structs using componentToStruct and structToComponent, you can set and retrieve annotations that provide information about the type of Uniface object and reconnect processing information for occurrences. 

The componentToStruct function allows you to configure whether some, all, or none of these tags are generated in the component Struct. The structToComponent command correctly interprets them if they are present. 

Table 1. Annotation Tags for Uniface Component-Struct Conversions  Tag  |  Values  |  Comments  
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
  
## Example: Component Tags Struct

     [ENT01.MODEL01]
        [$tags]
          [u_type] = "entity"
        [OCC]
          [$tags]
            [u_type] = "occurrence"
            [u_id] = "BBJDMDE="
            [u_crc] = "0003C580"
            [u_status] = "est"
          [ID] = "01"
            [$tags]
              [u_type] = "field"
          [NAME] = "Name 01"
            [$tags]
              [u_type] = "field"

**Related Information**  

structToComponent

[componentToStruct](componentToStruct.md "Place component data in a Struct.")

[$tags](tags.md "Get or set annotations for a Struct.")

[$istags](istags.md "Checks whether the Struct is a $tags Struct containing annotations.")