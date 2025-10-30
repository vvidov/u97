[📋 Table of Contents](../toc.md)

---

# Customize the Application Generator

By default, Uniface generates a three-tier application with a layout and structure for maintaining data. For example, by default, all the fields in the application model are displayed on the presentation tier and all the fields can be edited.

However, if you prefer a different layout and structure, you can do either or both of the following:

  * Customize the Application Generator (uugesv08.frm) so that a different layout and structure is generated for your three-tier application.

  * Create a new version of the Uniface defaults and use the new version when generating and creating components, entities and fields.

![Caution icon](../images/caution_icon.jpg)Caution:

Ensure the integrity of your application by modifying the Application Generator and Uniface defaults before you start developing your applications.

Updates to the Uniface defaults are implemented during generation as well as when a component, entity, or field is manually created. On the other hand, updates to the Application Generator have no effect on manually created components, entities, or fields. Note, however, that the Application Generator is used to specify the version of the Uniface defaults to be used to create and generate application models and components.

![Note icon](../images/note_icon.gif)Note: Uniface ships the source code of the Application Generator in the XML file uugesv08.xml. To compile the Application Generator, import umeta.xml because it contains the model defined entities used by the Application Generator.

Do the following to customize the Application Generator: 

  1. Import the Application Generator (uugesv08.xml) and its model defined entities (umeta.xml) from the uniface\misc folder of your installation directory.

  2. Modify the source code according to your requirements. For example, you can change the maintenance pattern to a shopping cart pattern, you can specify which components are to be generated or you can specify a new version of the Uniface defaults in the component-level Defines trigger.

  3. Compile, test, and use the modified Application Generator. Ensure that the UDE can locate the modified Application Generator. If necessary, modify idf.asn to specify the location of uugesv08.frm.

**Related Information**  

Generating Services and Reports

Create a New Version of the Uniface Defaults