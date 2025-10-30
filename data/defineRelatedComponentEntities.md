[📋 Table of Contents](../toc.md)

---

# Define Related Entities in the Component Structure

When entities are defined in a relationship in the application model, you must nest them in the component data structure. This defines the physical path from the outer entity to each inner entity. The compiler recognizes a relationship between the entities and Uniface enforces the relationship. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.

  * Draw the primary key of the one entity and not the foreign key of the many entity. 

  * Draw a foreign key field only if:

    * The one entity to which it refers is not defined as a component entity on the component 

    * The entities in the relationship are not nested inside each other

  * Do not define key fields more than once. 

This is not a problem if you nest an entity to establish a path to a related entity and you do not include fields for the outer entity.

  * Do not manipulate a foreign key with Proc code and avoid modifying the Proc code in its Leave Modified Key trigger. 

When related entities are nested inside each other, Uniface automatically handles the data transport from primary to foreign key. Manipulating the foreign key can interfere with this.

  * Outer entities can contain up to 64 child entities and be nested to a maximum depth of eight levels.

**Related Information**  

[Related Component Entities](childComponentEntities.md "Entities are related if they are defined in a relationship in the application model. When used in components, related entities must be nested inside each other so that Uniface can enforce the relational integrity. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.")

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")

Relationships

[Defining the Component Structure of a Component](defineComponentDataStructure.md "The component structure of a component defines the data it uses and the order in which it processes and accesses the data.")