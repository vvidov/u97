[📋 Table of Contents](../toc.md)

---

# Load Fields

Load multiple fields into a component entity. 

You cannot use Load Fields if component entity already contains one or more fields. 

By default, the fields are loaded in the order they have been defined in the application model. All fields for the entity are displayed. 

## Layouts

Table 1. Layouts  Button  |  Effect  
---|---  
Freeform |  Fields and labels are loaded one after another, from left to right, wrapping from top to bottom. Labels are associated with each field with no space between them. Line wrapping does not separate a label from its associated field.   
Horizontal |  Same as Freeform, but labels are painted above each field. Uniface handles each field and its associated label as one unit.  Not available for server pages.  
Tabular |  Labels are drawn above each associated field and tabbed into columns according to the size of the drawn entity. Each label or field unit is positioned so that it does not overlap the left margin of the next column.   
Vertical (default)  |  Each label or field unit is loaded on a separate line. They are positioned so that no label overlaps the vertical edge or left margin of the column of fields. No space is inserted between the widest label and its associated field, and no space is inserted between lines.   
  
## Fields

  * [Field Name](LD_FLDS_FIELD_NAME.md "Lists the names of the fields as defined in the application model; read-only.")

  * [Widget Type](LD_FLDS_WIDGET_TYPE.md "The widget type for the field as defined in the application model. This is a read-only field.")

  * [Label](LD_FLDS_LABEL.md "The label for the field, as defined in the application model.")

  * [Width](LD_FLDS_WIDTH.md "The width of the field.")

  * [Depth](LD_FLDS_DEPTH.md "The depth of the field, as it is loaded into the Paint Tableau.")

## How to

[Loading Fields in Components](Load_a_field_into_an_entity.md "Loading fields into a component entity adds them to the component data structure. If a component entity is based on an entity in the application model, it is easier to load multiple fields at once, rather than adding fields individually.")