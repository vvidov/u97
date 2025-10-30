[📋 Table of Contents](../toc.md)

---

# Defining Modeled Fields

Fields belong to entities, so an entity must be defined before you can define its fields.

![Tip icon](../images/tip_icon.jpg)Tip: Defining fields is faster if you first define common field interface, syntax, and layout templates. You can also create field templates and use those as the basis for creating fields. 

![Note icon](../images/note_icon.gif)Note: It is recommended that you define no more than 256 fields in any one entity.

To define a modeled field:

  1. In the Define Entities dialog of the Model Editor, click Fields. 

  2. To create a new field, click New and enter a Field Name and Description. 

  3. Optionally, apply a field template. Select the field and choose Edit ► Apply Field Template, then select the field template you want to use.

![Note icon](../images/note_icon.gif)Note: When you apply a field template to a field, the definitions of the template are copied to the field, not inherited. However, the definitions in the field interface, syntax, and layout templates are inherited. Any changes you make to these templates are automatically applied in fields that use the template. 

  4. Define the properties to specify the default appearance and behavior of the field when it is used in components. 

The following properties can only be defined in the model and cannot be modified in component fields that are based on the model: 

     * Data Type

     * Characteristics

  5. Specify the Field Interface, Field Syntax, and Field Layout properties, either by selecting a template that you have already defined, or by entering shorthand codes in the appropriate field.

A shorthand definition only specifies properties for the current field. To apply specific properties to multiple fields, use a template. 

  6. Choose the default widget and HTML control and set their properties (click >>). 

![Tip icon](../images/tip_icon.jpg)Tip: When you first define the fields, you may choose to accept the default values, and change the values later when you have basic functionality working.

  7. To specify the initial value that appears in the field at run time, enter a value in the Initial Value property. For fields with the Widget Type set to Command Button, this value is displayed as the text (or image) for the button.

## What to Do Next

After the fields are defined, define a primary key for the entity. For more information, see Defining Keys for Modeled Entities.

**Related Information**  

Field Interfaces

Field Layout

Field Syntax