[📋 Table of Contents](../toc.md)

---

# Generating Static Server Pages

Server pages are part of the presentation tier of a web application. They typically use session services to provide access to the data.

## Before You Begin

If you have not yet done so, generate component subtypes for the entities in your application model. For more information, see [Generating Component Subtypes](Generate_component_subtypes.md).

  1. Generate session services and DTDs. 

The generated DTDs provide the entities and fields that are to be displayed on the generated server pages. 

  2. Define presentation logic in the USP subtype.

  3. To generate server pages for all entities defined as business objects in the application model:

To generate all the server pages:

     1. Open the application model in the Model Editor.

     2. Choose Edit ► Generate Server Pages.

This generates server pages from all the USP subtypes that have been generated from entities defined as business objects in your application model.

  4. Alternatively, to generate a server page for a specific entity select an entity in the application model, and choose Edit ► Generate Server Pages.

  5. Test your generated three-tier application.

  6. Use the Component Editor to customize the three-tier application by, for example, adding HTML controls to the generated Uniface Server Pages.

Optionally, perform your customizations on a copy of the generated components. By keeping the originals, you have a simple access path to your data. In addition, you can use the generated three-tier application to populate the database with test data.

During regeneration Uniface prompts you to save Proc code and properties. After regeneration the initially generated components are overwritten.

  7. Instead of generating server pages, you can manually create them in the Component Editor. Uniface default layouts and Proc code are provided when you create components in the Component Editor.

However, if you manually create server pages, you do not receive the operations and maintenance pattern that Uniface provides when generating components.

**Related Information**  

Uniface Defaults for New Model Objects

[Generating Session Services](Generate_session_service_components.md "Session services implement business rules relating to one or more entities. You can generate session services and DTD for all entities defined as business objects in the application model, or for a specific entity within it.")