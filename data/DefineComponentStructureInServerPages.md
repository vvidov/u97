[📋 Table of Contents](../toc.md)

---

# Define the Component Structure of Server Pages

The component structure specifies the data entities required by the component and how they are related to each other. Modeled component entities can be renamed to reference entities in the application model, inheriting their properties and behavior. Non-modeled component entities can be used for transitory, non-database data. 

  1. In the Component Editor, create or open the component.

  2. In the Structure window, select the component, right-click and choose Insert Entity ► As Child.

As a direct child of the component, this is recognized as an outer entity.

  3. Select the entity and choose Edit ► Rename Entity, and rename the entity.

You can select an entity from an application model, or give it another name, thereby creating a non-modeled entity. If the entity is not in the application model, it cannot be used to store persistent data in the database.

  4. If the entity is in the application model, load or insert the required fields on the component. For more information, see Loading Fields in Components..

For modeled component entities, all the fields defined in the model are loaded into the component entity. You can add non-modeled fields or delete modeled fields. If there are very many fields, delete those that are not required so that they are not retrieved at runtime. This improves performance.

For non-modeled entities, create any required fields.

  5. To change the order of fields in a component entity, or to change the order of component entities located at the same level, cut and paste the object to the new location using the Cut and Paste options on the Edit menu.. 

![Note icon](../images/note_icon.gif)Note: Although you can cut a field or entity using Ctrl+X, you must use the Paste menu option so that you can specify that it go Before or After the current object.

  6. Set the properties of the entity and its fields. Select the object, and choose Go To ► Object Properties). 

For modeled component entities, you can usually just use the values inherited from the model. However, you can always change properties to fit the specific component, thereby overriding inheritance.

  7. Define additional entities as required. Select an existing entity, choose Edit ► Insert Entity, then Before, After or As Child.

For more information, see Define Related Entities in the Component Structure.

**Related Information**  

Server Pages

[Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.")

[Constructing Static Server Pages](Constructing_Server_Pages.md)

[Defining the Component Structure of a Component](defineComponentDataStructure.md "The component structure of a component defines the data it uses and the order in which it processes and accesses the data.")