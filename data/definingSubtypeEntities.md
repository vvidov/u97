[📋 Table of Contents](../toc.md)

---

# Defining Subtype Entities

A supertype entity object must be defined before creating the subtype. The supertype must be in the same model as subtype. 

  1. In the Entity Editor, select an entity. From the Go To menu, choose Functional Subtype (or Component Subtype). 

![Note icon](../images/note_icon.gif)Note: Although you can also define component subtypes, it is preferable to have Uniface generate these to ensure that properties are set correctly. Choose Edit ► Generate Component Subtypes.

  2. In the Define Subtype form, click New and provide the Name and Description of the subtype.

Any fields and Proc that exist in the supertype entity are copied to the subtype entity. Because a subtype is essentially an alias to a relational table, fields to be stored in the database must be defined in the supertype to ensure that there is an associated column.

  3. Specify the defaults that should apply to the subtype entity and fields. 

All the properties are initially inherited from the supertype entity but you can change these values to make them appropriate for the subtype.

  4. In the Proc Editor, adjust Proc code for the entity. 

All Proc definitions are initially inherited from the supertype entity but you can override or add to these definitions as required.