[📋 Table of Contents](../toc.md)

---

# Constructing Components

The type of components you create depend on the architecture of the application. Desktop applications use forms for the user interface whereas web applications use server pages. All applications can use services to handle the business logic, but it you're application is multi-tier, you will also need session services for data access. 

## Before You Begin

  * If the component will access data stored in a database, ensure the application model is defined. For more information, see Modeling the Application.

  * If you plan to base the component on a component template, ensure that the template is defined first. For more information, see Defining Component Templates.

All components can be created following the same basic procedure, although there are variations that depend on the kind of component you are creating. For example, services do not have a layout, whereas reports and server pages have special elements and considerations that apply when you define the layout. 

  1. From the Start Page, select that type of application you are building (Desktop, Web, or Mobile), and click the link for the desired component editor. 

Alternatively, click Editors menu and choose the desired component type. 

Either the Open dialog is displayed, or the last edited component is displayed.

  2. Depending on the context, do one of the following:

     * In the Open dialog box, click the New Object icon, enter a Name and optional Description, and click OK. If you want to base the component on a component template, click Yes when prompted.

     * In the editor, choose File ► New, and enter a unique component name in the displayed dialog box. If you want to base the component on a component template, select the checkbox.

  3. Optionally, specify the component properties, component-specific properties, and window properties (if applicable). From the Go to or pop-up menu, choose the type of properties.

     * Component Properties define general component behavior, such as memory management and the use of a library. 

     * Component-specific properties determine characteristic or behavior that is only applicable to the specific type of component. For example, you can prevent your users from updating any data in a form component, whereas this is not applicable for service or report components.

     * Window Properties are applicable only to form components and determine behavior such as whether the window containing the form can be minimized or have a system menu.

To begin with, you can accept the defaults and later go back to change properties as required.

  4. Define the component entities and data structure. 

For form and report components, use the Layout Editor. For server page and service components, use the Structure window of the Component Editor. 

The component structure specifies the data entities required by the component and how they are related to each other. Modeled component entities can be renamed to reference entities in the application model, inheriting their properties and behavior. Non-modeled component entities can be used for transitory, non-database data.

  5. Optionally, modify the properties of entities and fields. Select the object and choose Object Properties from the Go To or pop-up menus.).

For modeled component entities, you can usually just use the values inherited from the model. However, you can always change properties to fit the specific component, thereby overriding inheritance and creating a component variation. The icon beside a property indicates where it was defined.

![Tip icon](../images/tip_icon.jpg)Tip: To revert a component variation to the model default, double-click the icon adjacent to the property.

![Note icon](../images/note_icon.gif)Note: Using Proc, you can change the values of many properties dynamically at runtime, including layout properties that determine the position of fields. 

  6. Modify the layout of presentation components.

Defining the data structure of forms and reports also creates the basic layout, but you can modify and enhance the layout by: 

     * Adjusting the size and position of the component, entities, and fields.

     * Setting the number of occurrences to be displayed.

     * Changing the widgets, fonts, colors, labels, and so on.

     * Adding split bars and borders

For statics and dynamic server pages, the layout is XHTML-based. Use the Server Page Layout Editor or a third-party HTML editor. 

  7. Define component-specific functionality using the Proc language. 

Uniface provides a great deal of default behavior, especially with regard to data retrieval and storage, locking, and transaction control. You can enhance or override Uniface's default behavior and behavior inherited from the model.

  8. Compile and test the component. 

**Subtopics**

  * Defining the Component Structure of a Component  
The component structure of a component defines the data it uses and the order in which it processes and accesses the data. 
  * Define Related Entities in the Component Structure  
When entities are defined in a relationship in the application model, you must nest them in the component data structure. This defines the physical path from the outer entity to each inner entity. The compiler recognizes a relationship between the entities and Uniface enforces the relationship. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.
  * Loading Fields in Components  
Loading fields into a component entity adds them to the component data structure. If a component entity is based on an entity in the application model, it is easier to load multiple fields at once, rather than adding fields individually. 
  * Constructing Service Components  
Create service components if you need to separate business from presentation logic or provide functions or calculations that can be used by multiple components. 

**Related Information**  

Components

Define the Data Structure of Forms and Reports

Constructing Service Components

Constructing Static Server Pages

Constructing Dynamic Server Pages

Development Considerations for Performance and Scalability