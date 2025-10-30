[📋 Table of Contents](../toc.md)

---

# Entity Services

Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database. 

Entity services are useful when you want to separate presentation logic from business logic. Because they are restricted to operations for a single entity, entity services are useful only when several components need access to such single-entity functionality. 

When compiled, an entity service is saved as a file with the extension .esv.

![Graphical content.](../images/entityserviceandobjectentity.jpg)

## Activating Entity Services

Entity services are activated implicitly by components such as forms, whose data access path is set to the entity service rather than directly to a DBMS. When such a form is activated, Uniface creates an entity service instance, which can then be used by other component instances that share the same transaction. An entity service that is activated in this way is automatically deleted when the original form is deleted. 

Entity services can also be treated like any other service and activated explicitly, using the newinstance and activate Proc statements. An entity service activates this way must be explicitly deleted using the deleteinstance statement. Otherwise, it is not deleted until the application ends.

Entity services use entity parameters to receive requests from the session services to store and retrieve data. 

## Entity Services of Functional Subtypes

![Note icon](../images/note_icon.gif)Note: When using entity services, it is not possible to use different entity services for an entity and its functional subtype at the same time.

For example, an entity E1 has a functional subtype E1SF and there is a 1-to-many relationship defined between E1 and E1SF. Component subtypes are generated for both E1 and E1SF, including entity services and session services. E1 uses E1ESV for accessing data and E1SF uses E1SFESV. 

On the session service (SSV) for E1, the SSV subtypes are used and E1SSV and E1SFSSV are drawn according to their 1-to-many relation. However, when storing the data, only the first entity service E1ESV is used and E1SFSSV is ignored. 

**Related Information**  

Generating Entity Service Components