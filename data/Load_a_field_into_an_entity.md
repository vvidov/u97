[📋 Table of Contents](../toc.md)

---

# Loading Fields in Components

Loading fields into a component entity adds them to the component data structure. If a component entity is based on an entity in the application model, it is easier to load multiple fields at once, rather than adding fields individually. 

![Note icon](../images/note_icon.gif)Note: The fields loaded into a component during development are part of the component's data structure. The fields that are loaded at runtime may include additional fields, as determined by the component entity's field list.

  1. Ensure the component entity contains no fields. You cannot use Load Fields if the component entity already contains one or more fields.

  2. In the Component Editor, select the entity into which you want to load the fields.

For forms and reports, the dimensions of the entity must accommodate the fields you want to load.

  3. Choose Edit ► Load Fields. 

The Load Fields form is displayed, listing the fields defined in the application model. Depending on the component type, it may also list the label, widget, and dimensions.

  4. Select the field or fields you want to load. 

To select one field, click the check box to the left of the field. To select all the fields displayed, click the Select All icon at the top of the column. 

  5. For forms and reports: 

     1. Optionally edit the label text, or change the widget, width, and depth of the selected fields.

     2. Select a layout for the fields:

Table 1. Layouts  Button  |  Effect  
---|---  
Freeform |  Fields and labels are loaded one after another, from left to right, wrapping from top to bottom. Labels are associated with each field with no space between them. Line wrapping does not separate a label from its associated field.   
Horizontal |  Same as Freeform, but labels are painted above each field. Uniface handles each field and its associated label as one unit.  Not available for server pages.  
Tabular |  Labels are drawn above each associated field and tabbed into columns according to the size of the drawn entity. Each label or field unit is positioned so that it does not overlap the left margin of the next column.   
Vertical (default)  |  Each label or field unit is loaded on a separate line. They are positioned so that no label overlaps the vertical edge or left margin of the column of fields. No space is inserted between the widest label and its associated field, and no space is inserted between lines.   
  
  6. For static and dynamic server pages, optionally edit the label. 

  7. To include labels, select Include Labels.

This option is not applicable to services.

  8. Click OK.

For forms and reports, if the dimensions of the entity cannot contain the fields you want to load, the entity is resized to accommodate the fields. If the layout can accommodate the extra dimensions, the entity is stretched to the right or downwards.

If objects are drawn both to the right and below the current entity, Uniface prompts you to copy the fields to the clipboard. If you do this, you can enlarge the entity frame and paste in the contents of the clipboard.

**Related Information**  

[Field Lists](FIELD_LISTS.md "A field list is a component entity property that determines how Uniface manages the fields when retrieving occurrences into the component. The field list includes not only the fields that are part of the component data structure, but also other fields that may be required, for example, because they are referenced in Proc code or part of a key.")