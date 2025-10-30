[📋 Table of Contents](../toc.md)

---

# Application Generator 

Unifaces Application Generator generates multi-tier applications from application objects in ten phases. 

By default, the application is generated in the following order: 

  1. Create component subtypes 

  2. Replicate relationships from parent to component subtypes 

  3. Generate entity service components 

  4. Compile entity service components 

  5. Generate session service components and DTDs 

  6. Compile sessions service components and DTDs 

  7. Generate form components 

  8. Compile form components 

  9. Generate server page components 

  10. Compile server page components 

**Subtopics**

  * [Generation of Session Services](Generation_of_the_session_services.md)  
Unifaces Application Generator can generate a session service from each SSV subtype in the application model. 
  * [Generation of Entity Services](Generation_of_the_entity_services.md)  
Unifaces Application Generator can generate an entity service from each ESV subtype in the application model.
  * [Generation of Forms](Generation_of_the_forms.md)  
Unifaces Application Generator can generate a basic form from each FRM subtype in the application model. 
  * [Generation of Static Server Pages](Generation_of_the_UNIFACE_Server_Pages.md)  
Unifaces Application Generator can generate a basic Uniface server page from each USP subtype in the application model. 

**Related Information**  

[Component Subtypes](Component_subtypes_for_three_tier_development.md "A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype.")