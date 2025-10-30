[📋 Table of Contents](../toc.md)

---

# Presentation-Logic Split for Server Pages

The data structure and layout definitions of all server pages are defined and stored separately. 

In form and report components, the layout of entity and fields defines the component data structure. This is not the case for server pages. Instead, the server page component structure is maintained using the Component Editor, and the web layout is maintained separately using an HTML editor. 

Separating the presentation (web layout) from the logic (component structure) provides a great deal of flexibility because the choice of who maintains the layout, and where and how it is maintained, is up to you. 

## Component Data Structure

The component data structure is defined and maintained in the Component Editor, in much the same way as a service. In the structure editor for the component window, you can right-click to insert entities, fields and labels. Alternatively you can use the buttons in the toolbar near the bottom of the structure editor window.

Figure 1. Server Page Component Structure  
![Graphical content.](../images/dsp_dataStructure.gif)

Uniface provides facilities for creating the XHTML to represent this data in the web layout, which is required to bind the web layout to the component structure at runtime. From the Component Editor, you can choose Copy as HTML to generate the XHTML code to the clipboard so you can copy it into the web layout. If you are using the integrated Server Page Layout Editor, you can also do this by choosing Insert Uniface object.

![Graphical content.](../images/dsp_copyAsHtml.gif)

The XHTML code produced depends on whether you are defining a static or a dynamic server page, primarily because the binding mechanism is different. For more information, see [Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md "Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.").. 

## Web Layouts

Web layouts can be stored in the Repository, or as .hts files. If they are stored as files, multiple files can be used to create a single web page at runtime, for example a header, footer, and body layout. When stored in the Repository, it is only possible to have one web layout per server page.

Web layouts can be maintained using the integrated Server Page Layout Editor or using an external XHTML-compliant editor. 

This means that the Web layout can be put in the hands of Web designers instead of being integrated in the Uniface definitions and editable only by Uniface developers.

**Related Information**  

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")

[Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md "Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.")