[📋 Table of Contents](../toc.md)

---

# Update Descriptors (ULANA and USYSANA)

Entity descriptors and component descriptors (signatures) are stored locally in ULANA.DICT and made globally available in USYSANA.TEXT. You can control which descriptors are included in USYSANA, and if desired delete them from ULANA.

  1. To create or update analyzed model information in ULANA:

     1. Choose File ► Analyze Model from any definition form in the Model Editor.

     2. Alternatively, start Uniface using the command line switch /conApplicationModel where ApplicationModel is the name of the specific model to be analyzed.

  2. To analyze all the application models in the current Repository, start Uniface using /con /all on the command line.

Component signature descriptor information is automatically updated in ULANA.DICT every time a component is compiled and every time a signature is compiled. 

  3. To update USYSANA:

     1. From the appropriate editor (Model Editor or Signature Editor), choose File ► Update USYSANA. 

     2. Specify the entity or component signature descriptors to be included in USYSANA using the Add and Remove buttons.

     3. Click OK when you are finished.

  4. To delete descriptors, you can:

     * From the Update USYSANA form, choose Edit ► Delete from ULANA.

     * From the Update USYSANA form, choose Edit ► Delete from USYSANA

**Related Information**  

[Descriptors](Descriptors.md "Descriptors are formal descriptions of entities or components that Uniface uses to control the interface to them. They include entity descriptors and component signatures. Descriptors are generated and stored either to resource files or to the Repository table ULANA.DICT, depending on how the Development Environment is configured.")