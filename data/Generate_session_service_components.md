[📋 Table of Contents](../toc.md)

---

# Generating Session Services 

Session services implement business rules relating to one or more entities. You can generate session services and DTD for all entities defined as business objects in the application model, or for a specific entity within it.

## Before You Begin

If you have not yet done so, generate component subtypes for the entities in your application model. For more information, see [Generating Component Subtypes](Generate_component_subtypes.md).

To generate session service components:

  1. Define business rules in the SSV subtypes.

  2. To generate session services and DTDs for all entities in the model:

     1. Open the application model in the Model Editor.

     2. Choose Edit ► Generate Session Services. 

This generates session services and DTDs from all the SSV subtypes that have been generated from entities defined as business objects in your application model.

  3. To generate a single session service and DTD from an entity that has been defined as a business object:

     1. Select an entity in the application model, and choose Edit ► Generate Session Service.

Although the session service and DTD are generated from a SSV subtype, you can also generate them from the Define Entity form or the Define Functional Subtype form, but only if the related SSV subtype has been generated from an entity that has been defined as a business object in the Define Entity form.

  4. For each session service to be generated, choose the fields to be included. 

You can include all fields, no fields, or some fields. This determines the contents of the DTD which is used to generate components in the presentation tier. In this way, you also control how the the presentation tier is implemented during this step. You can further control the presentation behavior by modifying the DTD in the DTD Editor.

  5. To extend the behavior of a session service, edit it in the Component Editor. 

     1. If there is not yet an appropriate DTD, generate one and edit it. For more information, see Working with DTDs.

     2. Implement a new component operation and let it interchange XML data according to the DTD as just defined. Implement the task-specific, composite business logic inside this operation.

In addition to editing the session service itself, you can perform your edits in the SSV subtype in the application model. For example, you can delegate data I/O to the entity service by changing the Default Data Access property of the SSV subtype from DBMS Path to Entity service. After editing, recompile the session service on which the SSV subtype is located.

**Related Information**  

Multi-Tier Applications

Session Services