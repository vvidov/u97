[📋 Table of Contents](../toc.md)

---

# Generating Forms 

## Before You Begin

If you have not yet done so, generate component subtypes for the entities in your application model. For more information, see [Generating Component Subtypes](Generate_component_subtypes.md).

  1. Generate session services and DTDs, because the generated DTDs provide the entities and fields that are to be displayed on the generated forms. For more information, see Generating Services and Reports.

  2. Define presentation logic in the FRM subtype.

  3. Generate forms for entities defined as business objects in the application model.

To generate all of your applications compiled forms:

     1. Open the appropriate application model in the Model Editor.

     2. Select Edit ► Generate Form.. This generates forms from all the FRM subtypes that have been generated from entities defined as business objects in your application model.

To generate a single form from an entity that has been defined as a business object, select an entity in the application model, and select Edit ► Generate Form.

The form is generated from a FRM subtype. If the FRM subtype has been generated from an entity defined as a business object in the Define Entity form, you can also generate it from the Define Entity form or the Define Functional Subtype form.

  4. Test your generated three-tier application.

  5. Use the component editor to customize the three-tier application, for example, by adding widgets to the generated forms.

Optionally, customize _copies_ of the generated components. By keeping the originals, you have a simple access path to your data. In addition, you can use the generated three-tier application to populate the database with test data.

During regeneration, Uniface prompts you to save Proc code and properties. After regeneration the initially generated components are overwritten.

  6. Instead of generating forms, you can manually create them yourself in the component editor. 

Uniface default layouts and Proc code are provided. However, if you manually create your forms, you do not receive the operations and maintenance pattern that Uniface provides when generating components.

**Related Information**  

[Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

[Component Subtypes](Component_subtypes_for_three_tier_development.md "A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype.")

[Generating Component Subtypes](Generate_component_subtypes.md)

Generating a Basic Three-Tier Application

[Customizing a Generated Application](Customizing_a_generated_three_tier_application.md "When you use the Application Generator, a basic three-tier application is generated from the application model. However, you may want to customize your three-tier application by, for example, modifying the pattern used to generate components or delegating data access to the entity services. In addition, when entities or fields are added to the application model, you sometimes need to regenerate parts of the three-tier application.")