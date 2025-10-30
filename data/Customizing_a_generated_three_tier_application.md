[📋 Table of Contents](../toc.md)

---

# Customizing a Generated Application

When you use the Application Generator, a basic three-tier application is generated from the application model. However, you may want to customize your three-tier application by, for example, modifying the pattern used to generate components or delegating data access to the entity services. In addition, when entities or fields are added to the application model, you sometimes need to regenerate parts of the three-tier application. 

After generation, your development activities can use the generated application as a starting point. Development activities include adding HTML controls to the components in the presentation tier and adding business rules to the application model.

**Subtopics**

  * [Customize the Application Generator](Customize_the_Application_Generator.md)  

  * [Create a New Version of the Uniface Defaults](Customize_the_UNIFACE_defaults.md)  

  * Synchronize an Application with its Application Model  

  * Generating Services and Reports  
Services and report components are not automatically generated when generating a application components. However, Uniface enables you to customize the Application Generator so that these components can be generated for you.
  * Generating Entity Service Components  
Entity services implement simple business rules for a single modeled entity. You can generate entity services for all entities defined as business objects in the application model, or for a specific entity within it.
  * Delegate Data Access to Entity Service Components  
Instead of using the session services to handle communication with the data access tier, you can choose to use entity services. Entity services can handle simple business rules in distributed deployment environments that require centralized execution of simple business rules and centralized control of data access.

**Related Information**  

Application Generator