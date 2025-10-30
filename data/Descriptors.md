[📋 Table of Contents](../toc.md)

---

# Descriptors

Descriptors are formal descriptions of entities or components that Uniface uses to control the interface to them. They include entity descriptors and component signatures. Descriptors are generated and stored either to resource files or to the Repository table ULANA.DICT, depending on how the Development Environment is configured.

Each time you analyze an application model, entity descriptors are generated for the entities in that model. These entity descriptors are used when converting data, creating tables, importing and exporting data, and so on. 

When you compile components, the component signature descriptors are also generated and stored. Component signatures provide information about the component interface, such as the component name and the operations it contains. In a runtime environment, Uniface uses signature descriptors to activate component instances and their operations. 

Descriptors are generated and stored either to resource files or to the Repository, depending on how the Development Environment is configured. 

## Storing Descriptors as Resource Files

Storing descriptors as resource files simplifies source control and application distribution and deployment. 

If the $RESOURCES_OUTPUT setting is present in the assignment file, the descriptors and signatures are placed in resource files . Otherwise, they are placed in ULANA.DICT.

## Storing Descriptors in the Repository

Storing descriptors in the Repository adds extra steps to the deployment process, but is consistent with the way this was done in previous versions of Uniface

Descriptors are stored locally in ULANA.DICT and made globally available for other developers in USYSANA.TEXT. The ULANA entity is intended to be a local store of descriptors. For a global runtime repository, you must use USYSANA.TEXT. To copy descriptors from ULANA to USYSANA, choose File ► Update USYSANA. 

ULANA.DICT and USYSANA.TEXT can both be accessed at runtime if the $SEARCH_DESCRIPTOR assignment setting is used. However, for faster access to descriptors, create a UAR file or a Uniface Runtime Repository (URR) file. 

**Related Information**  

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

Update Descriptors (ULANA and USYSANA)

URR Files

Signatures

$SEARCH_DESCRIPTOR