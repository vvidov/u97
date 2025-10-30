[📋 Table of Contents](../toc.md)

---

# Component Integration Editor

The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform. 

You can use the Component Integration Editor to: 

  * Manually define the component model 

  * Reverse engineer existing Uniface applications

  * Pre-load packaged component definitions

Figure 1. Component Integration Editor  
![Component Integration Editor](../images/ComponentIntegrationEditor.png)

The Component Integration Editor consists of the following main areas, all of which combine to provide detailed information on components and the links between them: 

  * Access Pointsnavigate to subsystems and components.

  * Diagramrepresentation of the components in an application, and all the operations and links between components. 

  * Contentslist view of the components.

  * Linkslists the interactions (links) from the selected component to other components, showing the operation that implements the link, and the link type. 

  * Operationslist the public operations of the selected component as defined in the signature.

  * Attributeslists entities and keywords for the current component implementation. The fields are empty if the implementation is 3GL or operating system.

You can drag and drop components and link them to other components. Links appear as arrows, with the arrow color indicating the type of link. 

Use the Signature Editor to administer non-Uniface components and components with multiple implementations. 

For Uniface implementations, you can also invoke other editors from the Component Integration Editor. 

To start the Component Integration Editor, choose Integration in the Start Page, then click the Component Integration icon. Alternatively, choose Editors ► Component Integration. 

**Subtopics**

  * [Access Points](Access_points.md)  
An access point is a component in a subsystem that has a public interface, making the component accessible from other subsystems. 
  * Links  
Links represent the interaction between components. A component has operations that are called by other components, and it in turn calls operations in other components. 
  * Finding Search Strings in Components  
In component editors, you can search for strings in the Proc code of the current component. However, in the Component Integration Editor, you can find search strings in Proc code, names, keywords, descriptions, or comments in multiple components.