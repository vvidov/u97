[📋 Table of Contents](../toc.md)

---

# Component Entities

Component entities define the data used by a component. 

They can be of the following types:

  * Modeled entitiesbased on entities available in the application model, these component entities inherit the entity and field definitions from the model.

  * Non-modeled entitiesused only in the component, they can be used to represent transient data required only during component execution, or to provide functionality for command buttons (such as OK and Cancel). 

A component can contain multiple component entities. The way these entities are organized in the component data structure determines the default Uniface processing behavior at runtime.

When a component is activated at runtime, a component instance is created. The component instance creates an empty occurrence of each component entity it contains.

**Subtopics**

  * [Component Fields](ComponentFields.md)  
A component field is a data container that can be represented in many different ways. If a field in a component exists in a application model, it inherits the properties that were defined for it in the application model.
  * [Field Lists](FIELD_LISTS.md)  
A field list is a component entity property that determines how Uniface manages the fields when retrieving occurrences into the component. The field list includes not only the fields that are part of the component data structure, but also other fields that may be required, for example, because they are referenced in Proc code or part of a key. 
  * [Order of Fields in an Entity](FieldOrderInEntity.md)  
The order of fields in an entity influences performance because of a Uniface feature called _field subsetting_ , in which Uniface groups the fields in an occurrence into subsets of adjacent fields and then either formats these as groups or not.

**Related Information**  

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")