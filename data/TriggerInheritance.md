[📋 Table of Contents](../toc.md)

---

# Trigger Inheritance

Entity-level triggers and field-level triggers can be defined in the application model definitions for the entity or field. Modeled component entities and fields automatically inherit the triggers. If the model definitions are changed, the new definitions are recognized when the component is recompiled. 

If the inherited model definitions for a trigger do not describe the behavior needed in a particular component, you can define the same trigger in the component, creating a _component variation_ of the trigger. Defining the most commonly used or default situations in the application model, while coding the exceptions in the components, allows you to minimize the Proc code and maintenance that is required during development. 

Although triggers may be associated with a specific object, they may be defined at the level of a parent object. For example, it is possible to define a LeaveField trigger at the component level and have it used by all fields in the component. This is because the search order for locating trigger code is Field>Entity>Component. 

**Related Information**  

[Component Variations](COMPONENT_VARIATIONS.md "A component variation is a component object definition, originally inherited from a model object, and subsequently modified.")