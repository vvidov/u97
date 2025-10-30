[📋 Table of Contents](../toc.md)

---

# Importing and Exporting CASE Definitions

If you have developed a model in a CASE modeling tool , you can import the definitions into a Uniface application model. 

## Before You Begin

A CASE bridge conversion program is required to convert between the CASE Interface Format (CIF) files used by Uniface and the native CASE tool format.

![Caution icon](../images/caution_icon.jpg)Caution:

If you import a Uniface 8 CIF file into Uniface 9, be aware that the Uniface 9 Migrate Repository utility does not migrate the imported definitions. To properly convert Uniface 8 definitions to Uniface 9, you must export them from Uniface 8, import them into Uniface 9, and run the Migrate Repository utility. For more information, see Migrating to Uniface 9. 

  1. To import a CASE-designed model into a Uniface application model:

     1. Choose Go To ► Administration ► Exchange Models ► CASE Load. 

     2. Enter or select the target Model Name and the name of the .cif source File Name.

Click Browse to select a model and >> to select a file.

     3. Click Load. 

Uniface reads the file into a Uniface buffer, checks it for errors, and updates the Repository. Any errors are logged in the message frame.

  2. To export a Uniface application model into a CIF file:

     1. Choose Go To ► Administration ► Exchange Models ► CASE Unload. 

     2. Specify the model and entities you want to export.

        * To unload the entire application model, leave the Entity Name field empty.

        * To unload a specific entity or entities, enter the name of an entity. The name of the model is not included in the CIF file when you do this.

        * To select an entity, enter a retrieve profile and click Browse.To select an entity, enter a retrieve profile and click Browse.

     3. To include relationships in the output CIF file, select Export relationships  and specify the entities whose relationships you want to output. Do any combination of the following: 

        * Enter the name of each entity 

        * Enter profiles for the entities 

        * Leave one of the entity names blank to include all relationships to or from that entity

        * Leave both blank to include relationships for all entities in the selected model 

     4. Specify the output properties including the CIF File Name, Version, and whether to Include Empty Information Codes for empty fields in the output CIF file.

     5. Click Unload to create the CIF file.

     6. Use a CASE bridge conversion program to transfer the definitions in the file to a CASE tool.