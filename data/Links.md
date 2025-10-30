[📋 Table of Contents](../toc.md)

---

# Links

Links represent the interaction between components. A component has operations that are called by other components, and it in turn calls operations in other components. 

Links are properties of an implementationif you select another implementation as the default, any links to and from the component reflect this view. 

In the Component Integration Editor, links are shown as arrows, with the color of the arrowhead indicating the type of link. A single arrow can reperesent multiple links, either of the same type or different types. The individual links are shows in the Links tab.

The type of link between two components is based on whether: 

  * Proc code is used to identify a target component in the source component. 

  * The target component exists. 

  * The target component is an entity service. 

  * You have specified several possible target components for a link. 

  * The target component is defined as an access point. 

Table 1. Type of Links Link Type  | Description | Color  
---|---|---  
Modeled  | Source component implementation does not yet contain the code that calls the target component; created by developer. This enables you to model the interaction between components at an abstract level.  |  Light blue   
Resolved  | Proc code in the source component clearly identifies an operation in the target component; created by the compiler on the basis of the activate statement.  A link is resolved only if the name of the destination component is in the signature database.  |  Dark blue   
Semi-resolved  | One or more components have been identified that could resolve a link that was previously unknown. The link is only resolved at run time, when the target component is identified by a variable or a field.  |  Yellow   
Entity service  | Target component is an entity service.  |  Dark green   
Unknown entity service  | Target component was originally an entity service that can no longer be found; usually occurs because you have renamed or misspelled the name of the target entity service.  |  Light green   
Improper  | Links from components to private components in another subsystem. The target component is not an access point to its subsystem, so the link cannot be resolved.  |  Red   
Unknown  |  An unknown link is a link between two components where the component specified as the target of the link does not exist. Unknown links usually occur because you have renamed or misspelled the name of the target component.  |  Light gray   
Combined  | Two or more different kinds of link between components Combined links appear in the Diagram tab, with the individual links that make up the combined link appearing in the Links tab. All other links in this table can also appear in the Links tab. |  Black   
  
**Subtopics**

  * Working with Links  
To work with links, you need to be in the Component Integration Editor. You can use the options on the Link menu to create, resolve, and edit links.
  * [Hiding and Showing Links](Hiding_links_between_components.md)  
It can be useful to hide links if the diagram becomes too crowded or you don't need to see all links. For example, it is generally known that every component calls the help or authorization system, so links to these systems do not need to be shown.