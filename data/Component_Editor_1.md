[📋 Table of Contents](../toc.md)

---

# Component Editor

Each component type has its own editor, which provides a component-specific collection of tools for constructing and testing Uniface components and component templates. All editors have a Component Editor that can be used to view the component data structure, specify properties, enter Proc code in triggers, compile, and test the component. Presentation components also have a Layout Editor for defining the layout and appearance of the component.

The functionality available in the editor depends on the type of component. For example, the Service Editor does not contain triggers that are applicable only in form components, and it enables you to build the component data structure in the Structure window. Form and report components, on the other hand, define the data structure as part of the layout in the Layout Editor. 

Presentation components include a layout editor that enables you to graphically define the data structure, layout, user interface, labels, menus, panels, and appearance of the component. In the case of server pages, the layout tool is a complete HTML editor.

The menu bar and pop-up menus provide access to properties and component-related functionality. Items on the pop-up menu depend on the context (the type of component, the selected area of the component editor).

Use the Component Editor to view the component data structure, specify properties, enter Proc code in triggers, compile, and test the component.

Figure 1. Component Editor (Form)  
![Graphical content.](../images/ComponentEditor.png)

The Component Editor has the following resizable areas: 

  * Structure Windowview hierarchical structure of the current component; define the component data structure for services, including entity and session services.

  * Trigger Listview and navigate the triggers available to the current component. 

  * Proc Editorview and edit Proc code in the current trigger

  * Tagsview and navigate to bookmarks in triggers

**Subtopics**

  * Layout Editors  
The component editor for forms, reports, and server pages includes a layout editor that enables you to graphically define the structure and layout of the component. 

**Related Information**  

Component Editor Toolbar