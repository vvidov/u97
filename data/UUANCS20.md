[📋 Table of Contents](../toc.md)

---

# Update USYSANA Entities

When using the deployment facilities, you can restrict which entities are available.

For example, if you do not want Repository entities on the /IDF path to be generally available in the production environment, you can move the relevant analyzed entities to USYSANA.TEXT on the $UUU path. 

## Fields

  * [ULANA Entity name](ULANA_ENTITY_NAME.md "Entity descriptors that contain analyzed model information are generated each time you analyze an application model. Uniface stores this information in the entity ULANA.DICT in your current Repository, on the path $IDF where the source entities are stored. ULANA contains the entity descriptors for your local application models.")

  * [USYSANA Entity name](USYSANA_ENTITY_NAME.md "Before you click OK, you can select the entity in the USYSANA Entity Name list and click Remove to remove it from USYSANA.TEXT.")

## How to

[Update Descriptors (ULANA and USYSANA)](UPDATING_USYSANA.md "Entity descriptors and component descriptors \(signatures\) are stored locally in ULANA.DICT and made globally available in USYSANA.TEXT. You can control which descriptors are included in USYSANA, and if desired delete them from ULANA.")

**Related Information**  

[Descriptors](Descriptors.md "Descriptors are formal descriptions of entities or components that Uniface uses to control the interface to them. They include entity descriptors and component signatures. Descriptors are generated and stored either to resource files or to the Repository table ULANA.DICT, depending on how the Development Environment is configured.")