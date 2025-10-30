[📋 Table of Contents](../toc.md)

---

# Generating Entity Service Components

Entity services implement simple business rules for a single modeled entity. You can generate entity services for all entities defined as business objects in the application model, or for a specific entity within it.

## Before You Begin

If you have not done so yet, generate component subtypes for the entities in your application model. For more information, see [Generating Component Subtypes](Generate_component_subtypes.md).

  1. Define business rules in the ESV subtypes.

  2. To generate your applications compiled entity services, open the application model, and choose Edit ► Generate entity services. 

This generates entity services for all the entities in your application model.

Alternatively, to generate a single entity service, select an ESV subtype in the application model, and select EditGenerate Entity Service.

  3. To modify your applications entity services, edit the ESV subtype in the application model.

It is recommended that you not edit the entity service components or create new entity services in the component editor. When entity services are regenerated from the application model, modifications that have been made to the component are lost, so manually-created entity services are not updated. 

  4. After editing, recompile the entity service on which the ESV subtype is located. You can now redistribute or deploy the modified entity service.

**Related Information**  

[Entity Services](entityServiceComponents.md "Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database.")

[Generating Component Subtypes](Generate_component_subtypes.md)

Multi-Tier Applications