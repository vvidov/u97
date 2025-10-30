[📋 Table of Contents](../toc.md)

---

# Editing the Model in the Diagram Editor

You can use the diagram of the application model to edit the model itself.

To edit the model:

  1. Open an application model diagram. 

  2. In the Diagram Editor, navigate to the entity you want to edit.

In a large diagram, drag the view rectangle in the Overview window until the entity is visible in the diagram, or use the scroll bars. 

  3. Double-click the entity, field, key icon, or relationship for which you want to edit the properties. 

The appropriate property form is displayed, so you can:

     * Edit the properties of the entity. See [Defining Modeled Entities](Define_an_entity_within_an_application_model.md "Use the Model Editor to define entities in the model.").

     * Edit the field of the entity. See [Defining Modeled Fields](Define_a_field_within_an_application_model.md "Fields belong to entities, so an entity must be defined before you can define its fields.").

     * Edit the entity key. See [Defining Keys for Modeled Entities](definingKeys.md "You need to define the primary keys of entities before you can define the relationships. You can optionally define candidate keys.").

     * Edit the relationship. See [Defining Relationships](Define_a_relationship.md "Before defining a relationship, ensure that you have defined the fields and keys that will be used in the relationship.").

     * Edit the triggers of an entity or field. See Proc.

  4. Or, you can select an entity and click one of the buttons (Entities, Relationships, Triggers, Fields, or Keys) to edit the desired object.

![Note icon](../images/note_icon.gif)Note: If you have not selected a specific object in the diagram, you can still click one of these buttons to edit the properties of any entity (including its constituent fields, keys, relationships, and triggers) in your model.

  5. After you have made any changes to the model, ensure that the diagram is synchronized with the model. 

This is done automatically if you have selected Automatic for Synchronization Mode in the Diagram properties dialog. Otherwise, choose File ► Synchronize.

**Related Information**  

[Creating a Diagram of the Application Model](creatingAppModelDiagram.md)