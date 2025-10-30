[📋 Table of Contents](../toc.md)

---

# Component Editor

Use the Component Editor to view or define the component data structure, specify properties, enter Proc code in triggers, compile, and test the component. 

For forms and reports, you use the layout editor to define the component's data structure. It is then visible as a hierarchy in the Component Editor.

For server pages and services, you use the Component Editor to define the component's data structure before copying it to the layout. 

## Fields

  * [Component Editor Toolbar](ProcEditorToolBarAndMenu.md)

  * [Structure Window](structureWindow.md "The Structure window displays the hierarchical structure of the entities, fields, labels, headers, trailers, and frames in the current component.")

  * [Proc Editor](procEditorUDE.md "The Proc editor is a rich edit control used for writing Proc code. It is used throughout the Uniface Development Environment, wherever Proc is written.")

    * [Trigger List](triggerList.md "This window displays a list of triggers for the object selected in the Structure window.")

    * [Tags](tagTree.md "Tags are shortcuts to Proc modules. In the Trigger Editor and Component Editor, the Tags pane lists the tags available in the current trigger. Operations, extended triggers, and entries are automatically tagged, but you can also add manual tags.")

  * [HTML Source Editor](HTMLSourceEditor.md "The HTML Source Editor is a simple text editor for maintaining the layout of server page components. It enables you to directly edit the HTML code, preserving spaces, indents, line breaks, and formatting. It is intended for developers with expertise in HTML coding.") (server pages only, and only if selected in Component Preferences.)

## How to

  * [Constructing Components](componentDevelopmentProcess.md "The type of components you create depend on the architecture of the application. Desktop applications use forms for the user interface whereas web applications use server pages. All applications can use services to handle the business logic, but it you're application is multi-tier, you will also need session services for data access.")

  * [Constructing Forms and Reports](definingFormsAndReports.md "Forms and resports are presentation components used in client/server applications.")

  * [Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.")

  * [Constructing Static Server Pages](Constructing_Server_Pages.md)

  * [Constructing Service Components](DEFINING_SERVICE.md "Create service components if you need to separate business from presentation logic or provide functions or calculations that can be used by multiple components.")

  * [Defining Component Templates](Define_a_component_template.md "Defining component templates is the same as defining components of the same type, except that you can define generic entities and fields.")

**Related Information**  

[Component Editor](Component_Editor_1.md "Each component type has its own editor, which provides a component-specific collection of tools for constructing and testing Uniface components and component templates. All editors have a Component Editor that can be used to view the component data structure, specify properties, enter Proc code in triggers, compile, and test the component. Presentation components also have a Layout Editor for defining the layout and appearance of the component.")

[Layout Editors](layoutEditors.md "The component editor for forms, reports, and server pages includes a layout editor that enables you to graphically define the structure and layout of the component.")

[Server Page Layout Editor](ServerPageLayoutEditor.md "Use the Server Page Layout Editor to edit the layout of server pages.")