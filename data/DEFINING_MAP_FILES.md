[📋 Table of Contents](../toc.md)

---

# Defining Map Files

To create and edit map files you can use the Map File Utility. 

Define map files if you need to make changes when converting or copying data from one application model to another. 

  1. Create a map file:

     1. Choose Utilities ► Edit Map File to start the Map File Utility.

     2. Define the first entity mapping and click Unload to save the mapping to a file.

Once the file is saved to disk, you can define additional mappings.

     3. Optionally, click More to add file comments.

  2. Define the entity mappings:

     1. Start the Map File Utility and click Load to open an existing map file.

     2. For each entity mapping, specify the Target Model, Target Entity, Source Model, and Source Entity, in that order.

You cannot define duplicate entity mappings. If you do, the current duplicate occurrence is automatically deleted when you leave the field.

     3. Optionally, add Comments. 

     4. For each entity, define the field mappings. 

     5. Click Unload to save the map file.

  3. Define the field mappings:

     1. In the Map File Utility, select an entity mapping. 

     2. Select Copy Corresponding Fields to copy the contents of the source field to the target field whenever the source and target fields both have the same name.

     3. Click New in the Details frame to add a new field mapping.

     4. Specify the Target Field and Source Field, then click Edit. 

This displays the Define Field Mapping  form.

     5. Select a condition for the field mapping in Use Mapping. 

If you choose an option other than Always, specify the character to match in the adjacent field.

This field determines the criteria that must be met before the data is copied, using the mapping specified in the Mapping options. 

     6. Set the Mapping options. 

     7. Optionally, add Comments.

     8. Click OK to return to the Map File Utility. The Extraction field displays the field mapping you have defined.

**Related Information**  

Map Files

Using Map Files