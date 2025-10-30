[📋 Table of Contents](../toc.md)

---

# Server Page Editor

The Server Page Editor enables you to create the user interface of Uniface Web applications. It consists of the Component Editor and an integrated web page editor. 

The Component Editor contains the logic of the server page, such as the component data structure (entities and fields), and the Proc code in triggers. 

The default layout editor is a graphical editor, which enables you to define the layout of server pages. Unlike the layout editors for forms and reports. The Server Page Layout Editor It has its own menu bar, toolbars, and tabs for displaying different views, and much other functionality. 

If you prefer, you can use the HTML source editor to maintain the layout, you can do so. However, it does not provide the same support for binding and navigating to Uniface objects in the component structure.

The component data structure can be copied and pasted to the layout, either from the Component Editor or from the Server Page Layout Editor.

![Caution icon](../images/caution_icon.jpg)Caution:

The component data structure and layout are not automatically synchronized. If you add a new field in the Component Editor, you must also copy it to the layout. 

**Subtopics**

  * [HTML Source Editor](HTMLSourceEditor.md)  
The HTML Source Editor is a simple text editor for maintaining the layout of server page components. It enables you to directly edit the HTML code, preserving spaces, indents, line breaks, and formatting. It is intended for developers with expertise in HTML coding.
  * Server Page Layout Editor  
The Server Page Layout Editor is an integrated Web page editor that enables you to define the layout of server pages. It has its own menu bar, toolbars, views, and much other functionality, and supports binding and navigating to Uniface component entities and fields.
  * [Choose the Layout Editor for a Server Page](ChooseLayoutEditorForServerPage.md)  

  * [Using the Server Page Layout Editor](How_to_Use_the_Layout_Editor.md)  
The Server Page Editor provides extensive functionality for defining the structure and appearance of server pages. The tips and procedures described here are intended to get you started.

**Related Information**  

[Component Editor](Component_Editor_1.md "Each component type has its own editor, which provides a component-specific collection of tools for constructing and testing Uniface components and component templates. All editors have a Component Editor that can be used to view the component data structure, specify properties, enter Proc code in triggers, compile, and test the component. Presentation components also have a Layout Editor for defining the layout and appearance of the component.")

[Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.")

[Constructing Static Server Pages](Constructing_Server_Pages.md)