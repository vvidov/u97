[📋 Table of Contents](../toc.md)

---

# Generation of Entity Services

Unifaces Application Generator can generate an entity service from each ESV subtype in the application model.

The name of an entity service is derived from the ESV subtypes parents entity abbreviation, and it is extended with the suffix ESV. 

Entity services are generated from a default component template, named UESVDEF. UESVDEF is a component template, so entity services inherit component-level properties and triggers from it. 

The generated entity service structure contains one entityits related ESV subtype. Properties and triggers at the entity and field level are inherited from the application model. 

Entity services are automatically compiled after they have been generated. 

**Related Information**  

[Entity Services](entityServiceComponents.md "Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database.")