[📋 Table of Contents](../toc.md)

---

# Migrate Static Server Pages (USPs)

The web layout of server pages can be stored in the Repository definition of the server page, or externally as .hts files. 

In Uniface 8, the web layout is always stored externally in skeleton files, so these USPs are missing an internal layout. When migrating to Uniface 9, you have the option of generating an internal layout or continuing to use the external layout.

Table 1. Action on missing internal web layoutOption | Description  
---|---  
Do nothing | No internal web layout is generated. The server page property Use internal layout storage in the USP definition is set to False, and the HTML Source Editor set as the default layout editor.  
Generate by importing HTML Skeleton | Generates an internal web layout based on the skeleton files for the migrated server pages. Sets the server page property Use internal layout storage in the USP definition to True. ![Note icon](../images/note_icon.gif)Note: If you choose this option, ensure that the skeleton files are accessible by the Migration Utility, either by copying them into the working directory or modifying the [FILES] section of the idf.asn assignment file to specify the .hts file locations.   
  
USPs created with Uniface 9 prior to Uniface 9.4 always have an internal layout. However, it was possible to manually create external layouts and use them at runtime using the $SEARCH_SKELETON assignment. For these USPs, you can now clear the Use internal layout storage server page property. Uniface will then discard the internal layout. If you subsequently change it back to True, Uniface will generate a new layout from the defaults, and you will have to insert the component structure into the layout. For more information, see [Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.").

![Note icon](../images/note_icon.gif)Note: At runtime, for server pages that have no internal layout, Uniface automatically searches externally for skeleton files. For more information, see [$SEARCH_SKELETON](SEARCH_SKELETON.md "Specify the order of searching for layout definitions of server pages.").

**Related Information**  

[Migrating the Repository](MigrateRepository.md "Uniface provides a migration utility for migrating the Repository from Uniface 8 to 9.")

[HTML Source Editor](HTMLSourceEditor.md "The HTML Source Editor is a simple text editor for maintaining the layout of server page components. It enables you to directly edit the HTML code, preserving spaces, indents, line breaks, and formatting. It is intended for developers with expertise in HTML coding.")