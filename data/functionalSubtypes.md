[📋 Table of Contents](../toc.md)

---

# Subtype Entities

Subtype entities (also referred to as subtypes) are specializations of entities. A subtype is the equivalent of an alias for a relational table and does not exist as a physical table in its own right. Fields and relationships defined for the supertype entity (the entity specialized by the subtype) are reproduced in the subtype. Uniface distinquishes between functional subtypes and component subtypes.

![Note icon](../images/note_icon.gif)Note: Subtypes are not the same as data modeling subtypes, such as those used in UML. 

_Functional subtypes_ can be used in circumstances when you need to:

  * Define multiple relationships between two entities. 

  * Define a one-to-many relationship where both the one entity and the many entity are the same entityfor example, a manager is an employee, but and also has a relationships with multiple other employees.

  * Create subdefinitions or roles in an entityfor example, country can be country of birth and country of residence. 

  * Define a set of constraints in an entity or to define subsets of data.

_Component subtypes_ specialize the entity for use in specific components, such as a form or a service. They can specify different properties. For example, subtype entities for a form component contain properties affecting the user interface, whereas the component subtype for a service, which has no user interface, does not. Component subtypes are usually generated rather than being created manually.

The referential integrity for subtypes is the same as their supertypes. Thus, if you define a relationship between two entities, the relationship is inherited by the subtypes of the two entities. This can be overridden by defining relationships for the subtypes themselves. 

For example, if you define two relationships, one for the functional subtype and one for the supertype, both use the same many entity. The relationship that is used depends on whether you use the subtype or the supertype in the component. At run time, Uniface tries to match the primary key in the one entity to a field in the many entity. This can make it appear as though a subtypes relationship is being inherited by its supertype. 

**Subtopics**

  * [Component Subtypes](Component_subtypes_for_three_tier_development.md)  
A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype. 
  * [Defining Subtype Entities](definingSubtypeEntities.md)  
A supertype entity object must be defined before creating the subtype. The supertype must be in the same model as subtype. 
  * Subtype Entity Examples  
You can use subtypes to model multiple relationships, roles in a relationship, or to use the same entity more than once in a component, as shown in these examples.

**Related Information**  

[Defining Subtype Entities](definingSubtypeEntities.md "A supertype entity object must be defined before creating the subtype. The supertype must be in the same model as subtype.")

[Component Subtypes](Component_subtypes_for_three_tier_development.md "A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype.")