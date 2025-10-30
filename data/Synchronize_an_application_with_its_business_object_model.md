[📋 Table of Contents](../toc.md)

---

# Synchronize an Application with its Application Model

You must synchronize your generated three-tier application with the application model when you create new entities, fields, and relationships. 

Follow the appropriate steps, depending on the change made in the model:

  1. If you insert a new entity, first generate component subtypes for that entity. Next, generate an entity service for the new entity. If the entity participates in relationships, regenerate all the session services. If the entity does not participate in relationships, you only need to regenerate the session service for the entity itself.

  2. If you delete an entity from the application model, delete its entity service also. If the entity participated in relationships, regenerate all the session services.

  3. If you add or delete a field in an entity in the application model, regenerate the entity services for the entity and then regenerate all the session services so that referential integrity is updated. When the session service is regenerated, an updated DTD is also generated. In addition, for the correct fields to be displayed to the user, regenerate the presentation components. After regeneration, ensure that the components are compiled.

  4. If you add or delete a relationship in the application model, regenerate and recompile the session services.

  5. If you modify a delete constraint in the application model, regenerate and recompile the session services.

**Related Information**  

[Generating a Basic Three-Tier Application](Generating_a_basic_three_tier_application.md)

[Generating Component Subtypes](Generate_component_subtypes.md)