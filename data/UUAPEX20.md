[📋 Table of Contents](../toc.md)

---

# Component Integration Editor

Use Component Integration Editor  to organize components into subsystems during development, and to model, integrate, and navigate through the components of an application. The application can contain both Uniface and non-Uniface components.

Table 1. Areas of the Component Integration Editor Area  |  Description   
---|---  
Access Points |  Lists the subsystems in the Repository and the components that are access points in each subsystem. It also displays the results of a search in Proc code, keywords, comments, or descriptions, as a hitlist.   
Diagram Tab |  Displays a graphical view of interactions associated with the selected component.  
Contents Tab | Lists all the components in the Repository or in a selected subsystem.   
Links Tab |  Displays information on links from the selected component or arrow to other components.   
Operations Tab |  Displays a list of operations defined in the currently selected component.   
Attributes Tab |  Displays a list of entities, fields, and keywords for the currently selected component.   
  
## How to

  * [Defining Subsystems](Creating_a_subsystem.md "Use the Component Integration Editor to define subsystems.")

  * [Moving Components Between Subsystems](Moving_components_between_subsystems.md)

  * [Compiling Components in a Subsystem](Compiling_and_refreshing_components_in_the_Component_Integration_Editor.md "In the Component Integration Editor you can compile several components in one subsystem, or components from several subsystems. This allows you to edit components at different stages and compile them in one step.")

  * [Working with Links](Modeling_a_link_in_the_Component_Integration_Editor.md "To work with links, you need to be in the Component Integration Editor. You can use the options on the Link menu to create, resolve, and edit links.")

  * [Choosing a Default Implementation](Choosing_a_default_implementation.md)

  * [Finding Search Strings in Components](Finding_Proc_code_names_keywords_descriptions_or_comments_in_components.md "In component editors, you can search for strings in the Proc code of the current component. However, in the Component Integration Editor, you can find search strings in Proc code, names, keywords, descriptions, or comments in multiple components.")

**Related Information**  

[Subsystems](Subsystems.md "Subsystems are named groups of related components that are in the same repository. They enable you to create functional groups when you are modeling and integrating an application, which can be useful for authorization and source control. However, subsytems have no effect on distribution or deployment.")

[Links](Links.md "Links represent the interaction between components. A component has operations that are called by other components, and it in turn calls operations in other components.")