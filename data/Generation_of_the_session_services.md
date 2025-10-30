[📋 Table of Contents](../toc.md)

---

# Generation of Session Services

Unifaces Application Generator can generate a session service from each SSV subtype in the application model. 

The name of a session service is derived from the SSV subtypes parents entity abbreviation, and it is extended with the suffix SSV. 

Session services are generated from a default component, named USSVDEF. Note that component-level properties and triggers are not inherited but copied, because USSVDEF is not a component template. 

The generated session service structure contains one type of entity: the SSV subtype. Properties and triggers at the entity and field level are inherited from the application model. 

Relationships in which the SSV subtype participates as a one entity or a many entity are pasted as inner up entities and inner down entities within the session service. This enables the session service to manage referential integrity. 

The include Proc operations LOAD, SAVE,and DELETEALL are provided in the U Library to enable the session service to receive XML streams from the database and to pass them to the components in the presentation tier. 

When session services are generated, the DTDs required for the implementation of the operations are also generated. A DTD is generated for each entity in the application model. The DTD is based upon the structure of the session service. The DTD name is the same as the session service name. 

For each session servic, you can choose if all fields need to be included, no fields need to be included, or you can select which fields need to be included. In this way, you can steer the generation of the DTD. In addition, as the DTD is used for the generation of the components in the presentation tier, you also steer the implementation of the presentation tier during this step. 

Session services and DTDs are automatically compiled after they have been generated. 

**Related Information**  

Session Services

[Generating Session Services](Generate_session_service_components.md "Session services implement business rules relating to one or more entities. You can generate session services and DTD for all entities defined as business objects in the application model, or for a specific entity within it.")