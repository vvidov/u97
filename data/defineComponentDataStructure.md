[📋 Table of Contents](../toc.md)

---

# Defining the Component Structure of a Component

The component structure of a component defines the data it uses and the order in which it processes and accesses the data. 

For information on nesting entities in the component structure, see Define Related Entities in the Component Structure.

  1. To define the data structure of forms and reports:

     1. In the Layout Editor, draw one or more entities on the component. 

To enforce referential integrity for related entities, draw the one entity inside another. Ensure that the entity area is large enough to accomodate the fields to be used.

     2. For each entity, insert the fields you want to use.

You can load the fields defined in the field list or draw and rename fields or widgets.

     3. To change the order of fields, drag them to the desired location. 

The change is reflected in the Structure window. The order of entities and fields determines the tab order in a form or server page.

  2. To define the data structure of services and server pages:

     1. Open the appropriate component editor and create or open a component.

     2. In the Structure window, select the component, right-click and choose Insert Entity ► As Child.

As a direct child of the component, this is recognized as an outer entity.

     3. Rename the entity and insert and rename the fields required. 

     4. To change the order of fields in a component entity, or to change the order of component entities located at the same level, cut and paste the object to the new location using the Cut and Paste options on the Edit menu.. 

![Note icon](../images/note_icon.gif)Note: Although you can cut a field or entity using Ctrl+X, you must use the Paste menu option so that you can specify that it go Before or After the current object.

**Related Information**  

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")

Loading Fields in Components

Constructing Forms and Reports

Constructing Service Components

[Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.")

[Constructing Static Server Pages](Constructing_Server_Pages.md)