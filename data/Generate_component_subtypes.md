[📋 Table of Contents](../toc.md)

---

# Generating Component Subtypes

  1. Open the application model or a specific modeled entity.

  2. For each entity, ensure that an entity abbreviation is defined for the parent entity (or subtype). 

The entity abbreviation is used by Uniface to name the component types that are to be generated in the next step. The first 13 characters of the abbreviation must be unique in the Repository.

An abbreviation is generated automatically for each entity by Uniface when an application model is created or migrated. 

![Note icon](../images/note_icon.gif)Note: Do not use NLS characters when defining the value of the Entity Abbreviation property, if the entities are to be used to generate a three-tier application.

  3. Ensure that the Business Object property is selected for each entity that is to be included in the generation process. 

Only entity services can be generated for entities that are not business objects.

  4. Choose Edit ► Generate Component subtypes.

The context determines whether subtypes are generated for multiple entities or specific entities.

     * Application model selectedgenerates component subtypes for all entities and functional subtypes in the application model.

     * Entity selectedgenerates component subtypes for a single entity.

To generate component subtypes for a single functional subtype, select an entity, choose Go To ► Functional subtypes and then choose Edit ► Generate component subtypes.

     * To generate component subtypes at the creation of an entity or functional subtype, choose Utilities ► Preferences ► Model Editor and select the appropriate optionAlways, Ask, or Never.

  5. Edit the newly generated component subtypes.

Open the modeled entity or functional subtype from which the component subtypes were generated, and choose Go to ► Component Subtypes. Select a component subtype to edit. For example, you can add or modify the business rules in the component subtypes.

  6. Component subtypes cannot be regenerated. To produce the same effect, delete them first and then generate them again. To delete a component subtype, choose Edit ► Delete Subtype from the Define Component Subtype form.

![Note icon](../images/note_icon.gif)Note: You can delete component subtypes only individually. To delete all the component subtypes for an entity or functional subtype, you must delete the entity or functional subtype itself.

**Related Information**  

Synchronize an Application with its Application Model

Multi-Tier Applications