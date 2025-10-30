[📋 Table of Contents](../toc.md)

---

# DTD Wizard

Define a new DTD in the current application model, or modify an existing DTD. 

The DTD Wizard displays the DTD structure as a tree, with entities, fields, and nodes represented as nodes in the DTD tree. 

To define or edit the elements in DTD, right-click and select the desired action from the pop-up menu.

To generate DTD declarations from the DTD Wizards tree structure, click OK.. 

Tto discard your changes, click Cancel , and return to the Define DTD form. 

## Pop-up Menu

  * Insert Entity Insert an entity as a child of the current DTD tree node or another entity. 

To insert entities not defined in an application model available in your Repository, define the appropriate declarations in the DTD Editor. 

  * Load FieldsLoad the fields of an entity as children of an entity node in the DTD tree. The fields must be defined for the entity in the application model. 

  * Insert FieldAdd a field as a child of an entity node. Use Rename Field to insert fields defined in your application model, or enter the name of a non-model field. 

  * Select AttributesSelect attributes for the current DTD tree node. 

  * Remove Remove an entity or field node and all its children from the DTD tree. 

  * Rename Change the name of a field, entity, or root node. Ensure that the new name is unique in the tree and that you follow the naming rules specified by the XML standard. 

When you rename a node, an entry is created in the default mapping between names of elements and names of Uniface fields and entities. 

## Fields

  * [DTD Item Name](DTD_Item_Name.md "This lists the DTD items that are direct children of the tree node selected in the tree view.")

  * [Uniface Name](UNIFACE_Name_1.md "Uniface field or entity a DTD item is mapped to. Read-only.")

## How to

Working with DTDs

**Related Information**  

[Defining DTD Mappings](Define_a_default_mapping_for_a_DTD.md "Define DTD mapping lists when you need to pass information via XML streams. You can define default mappings for a model and local mappings for specific components or operations.")