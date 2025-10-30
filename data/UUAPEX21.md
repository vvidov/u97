[📋 Table of Contents](../toc.md)

---

# Diagram Tab

The Diagram tab contains a diagram showing the links a component has with other components. 

The diagram shows the current component and any components that link to or from this component. Arrows between the component represent one or more links (interactions) and the color of the arrow head indicates the type of link.

The default implementation is displayed. 

## Menu Options

The following options are available on the View menu

  * Expand on Mouseovermoving the cursor over a component in the diagram displays a black arrow and a number indicating the number of source or target components. 

    * Current componentshows all the components that are the source or target for the component. 

    * For a component to the left of the current componentshows all its source components, and any target components, if these are visible in the current diagram. 

    * For a component to the right of the current componentshows all its target components, and any source components, if these are visible in the current diagram. 

  * Show Semi-Resolved Links

  * Show Hidden Components/Linksunhide previously hidden links and the component it links to or from

## How to

  * [Working with Links](Modeling_a_link_in_the_Component_Integration_Editor.md "To work with links, you need to be in the Component Integration Editor. You can use the options on the Link menu to create, resolve, and edit links.")

  * [Hiding and Showing Links](Hiding_links_between_components.md "It can be useful to hide links if the diagram becomes too crowded or you don't need to see all links. For example, it is generally known that every component calls the help or authorization system, so links to these systems do not need to be shown.")

**Related Information**  

[Component Integration Editor](UUAPEX20.md "Use Component Integration Editor to organize components into subsystems during development, and to model, integrate, and navigate through the components of an application. The application can contain both Uniface and non-Uniface components.")