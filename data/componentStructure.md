[📋 Table of Contents](../toc.md)

---

# Component Data Structure

Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other. 

For example, the following data structure shows a component that accesses employee information, including the department for which the employee works. It also shows a nonmodeled entity that will be used to contain user interface buttons for storing and deleting data. (The icons indicate which entities are inherited from the model.) 

Figure 1. Simple Data Structure  
![Component data structure](../images/DataStructureHierarchySimple.png)

The data structure determines the default behavior in retrieving, storing, and deleting data using the component. This behavior is determined by the _active path_ and by the relationships between component entities defined in the application model. The active path is the sequence in which entity, occurrence, and field-level processing takes place at runtime. It determines the order in which triggers are activated, as well as the tab navigation for forms and server pages. Although the default behavior can be overridden by Proc coding, it makes sense to use the behavior implicit in the data structure to avoid unnecessary coding.

The data structure of presentation components is reflected in their layout. In fact, it is defined by _drawing_ entities in the Layout Editor. The following illustration shows the layout view of the simple component structure (with fields added). 

Figure 2. Data Structure with FIelds, in Layout  
![Graphical content.](../images/DataStructureLayout..png)

For business logic components, there is no layout so the data structure is defined in the Structure Window.

**Subtopics**

  * [Related Component Entities](childComponentEntities.md)  
Entities are related if they are defined in a relationship in the application model. When used in components, related entities must be nested inside each other so that Uniface can enforce the relational integrity. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.
  * Unrelated Component Entities  
Entities are unrelated if they have no relationship defined between them in the application model. When used in components, unrelated entities do not need to be nested. In fact, nesting unrelated component entities is not recommended, although it is allowed. In this case, Uniface implements an _ad hoc_ relationship, and the compiler issues a warning when you compile the component.
  * Ensuring Referential Integrity  
You can ensure the referential integrity of data in Uniface applications by defining constraints in object properties, Proc code, and database scripts.
  * [Component Data Structure and Referential Integrity](ComponentDataStructureandReferentialIntegrity.md)  
Defining the data structure of a component influences how referential integrity constraints are checked. 

**Related Information**  

[Active Path](Active_path.md "The active path is the path to the data on which all your processing takes place, and where all the rules of that processing are applied. When the active path changes, the appropriate validation triggers are activated.")

Defining the Component Structure of a Component