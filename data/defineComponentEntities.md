[📋 Table of Contents](../toc.md)

---

# Define the Data Structure of Forms and Reports

Component entities specify the data accessed by a component. For forms and reports, you define component entities and data structure using the layout editor. 

  1. Open the component editor, and create a new component.

  2. Display the Layout Editor with its tool palette (if they are not visible).

Use the Toggle Layout Editor and Toggle Tool Palette icons, or select View ► Layout Editor.

  3. Click the Entity icon in the tool palette and draw a rectangle on the canvas.

  4. Right-click the entity and choose Rename, then rename the entity.

You can select an entity from an application model or give it another name, thereby creating a non-modeled entity. If the entity is not in the application model, it cannot be used to store persistent data in the database.

  5. For modeled entities, load the desired fields from the field list; see Loading Fields in Components. 

  6. Add other fields to the entity, as needed.

Select a widget icon or the field icon from the tool palette, draw the field rectangle within the entity frame, and rename the field. 

This creates the field and layout at the same time. By drawing a field inside an entity, you establish its parent.

  7. Define additional component entities and fields as required.

To enforce referential integrity for related entities, draw one entity inside another. Ensure that the entity area is large enough to accomodate the fields to be used.

By drawing one entity inside another, you establish the data structure relationship between the two. If there is no relationship in the application model, Uniface issues errors when the component is compiled.

For more information on defining related component entities, see Define Related Entities in the Component Structure

  8. Optionally, modify the properties of entities and fields. 

Select the object, and choose Go To and select the type of properties, for example Form Properties. 

For modeled component entities, you can usually just use the values inherited from the model. However, you can always change properties to fit the specific component, thereby overriding inheritance and creating a component variation. The icon beside a property indicatres where it was defined.

![Tip icon](../images/tip_icon.jpg)Tip: To revert to the model default from a component variation, double-click the icon adjacent to the property.

![Note icon](../images/note_icon.gif)Note: Using Proc, you can change the values of many properties dynamically at runtime, including layout properties that determine the position of fields. 

**Related Information**  

Component Entities

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")