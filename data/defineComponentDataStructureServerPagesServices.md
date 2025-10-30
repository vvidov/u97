[📋 Table of Contents](../toc.md)

---

# Define the Component Structure of Services

Unlike presentation components, you define the component entities and structure in the Structure window rather than a layout editor.

  1. In the Component Editor, create or open the component.

  2. In the Structure window, select the component, right-click and choose Insert Entity ► As Child.

As a direct child of the component, this is recognized as an outer entity.

  3. Select the entity and choose Edit ► Rename Entity, and rename the entity.

You can select an entity from an application model, or give it another name, thereby creating a non-modeled entity. If the entity is not in the application model, it cannot be used to store persistent data in the database.

  4. If the entity is in the application model, load or insert the required fields on the component. See Loading Fields in Components. 

For modeled component entities, all the fields defined in the model are loaded into the component entity. You can add non-modeled fields or delete modeled fields. If there are very many fields, delete those that are not required so that they are not retrieved at runtime. This improves performance.

For non-modeled entities, create any required fields.

  5. To change the order of fields in a component entity, or to change the order of component entities located at the same level, cut and paste the object to the new location using the Cut and Paste options on the Edit menu.. 

![Note icon](../images/note_icon.gif)Note: Although you can cut a field or entity using Ctrl+X, you must use the Paste menu option so that you can specify that it go Before or After the current object.

  6. Set the properties of the entity and its fields. Select the object, and choose Go To ► Object Properties). 

For modeled component entities, you can usually just use the values inherited from the model. However, you can always change properties to fit the specific component, thereby overriding inheritance.

  7. Define additional entities as required. Select an existing entity, choose Edit ► Insert Entity, then Before, After or As Child.

For more information on defining related component entities, see Define Related Entities in the Component Structure

**Related Information**  

Defining the Component Structure of a Component

Constructing Service Components