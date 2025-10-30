[📋 Table of Contents](../toc.md)

---

# Delegate Data Access to Entity Service Components

Instead of using the session services to handle communication with the data access tier, you can choose to use entity services. Entity services can handle simple business rules in distributed deployment environments that require centralized execution of simple business rules and centralized control of data access.

## Before You Begin

If you have not done so yet, generate component subtypes for the entities in your application model. For more information, see Generating Component Subtypes.

By default, communication with the data access tier is handled by session services. The SSV subtypes have their Data Access property set to DBMS. In this implementation, the session services are responsible for communicating directly with the DBMS driver. As a result, the Proc statements read, write, delete, and lock perform physical database updates, rather than a delegated operation on an entity service.

If data access is delegated to entity services, you must set the session service subtypes Data Access property to the appropriate entity service. The Uniface component engine transparently implements access to the entity service using entity parameters.

To delegate communication with the data access tier to the entity services: 

  1. Open the modeled entity from which the session service (SSV) subtypes were generated.

  2. Choose Go to ► Component Subtypes. 

  3. Select the SSV subtypes and change the Data Access property of each to the related entity service.

  4. In the Define Entity form, select Edit ► Compile Signatures to implement your modifications.

Alternatively, perform the above steps on the Uniface default used to create the SSV subtype. If you modify a Uniface default, all subsequent usage copies the implemented modification.

**Related Information**  

Generating Component Subtypes