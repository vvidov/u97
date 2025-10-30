[📋 Table of Contents](../toc.md)

---

# Cross-Reference Data and Facilities

Cross-reference data identifies where objects are used or referenced in application sources. For example, it can identify all the components that use a specific entity, and where and how the entity is referenced (in component structure, or at a particular line in a trigger). Uniface provides facilities for generating, maintaining, reporting, and using this cross-reference information. 

## Cross-Reference Data

Cross-reference data can be used to identify the objects that need to be included in distribution packages for deployment. It can also be used to analyze the impact of changes to the application during development, answering the question "what objects reference the modified object, and where are these references located?" 

When an object is compiled, references to the object are available in internal symbol tables. These symbol tables can be stored as files in the working directory, and they are used to generate cross-reference data in a repository table (UXCROSS.DICT). You can generate cross-reference reports from this table using the Repository Viewer. 

Figure 1. Cross-Reference Data in the Repository Viewer  
![Graphical content.](../images/RepositoryReportCrossRef.gif)

It is possible to automatically generate cross-reference data every time a component is compiled, but this can slow performance. Instead, you can configure Uniface to automatically store symbol tables to files during compilation and only update the UXCROSS repository table when required. 

## Cross-Reference Facilities

To configure generation of symbol table files and cross-reference data, use the [$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.") assignment setting to set the default compilation behavior. You can override this using the /sym command line switch (for example /frm /sym=2 UGRID*.

To update and maintain cross-reference data in the UXCROSS table, you can use the cross-reference utility (Go To ► Administration ► Cross Reference. This tool enables you to import symbol table files to the repository, as well as to delete cross-reference data. 

To view cross-reference data and generate reports, use the Repository Viewer.

You can also create your own utilities using $ude operations. For more information, see:

  * [$ude delete](ude_delete.md "Delete a symbol table or Proc listing, or a runtime object on the $RSO path.")

  * [$ude exist](ude_exist.md "Check whether a runtime object, symbol table, or Proc listing exists.")

  * [$ude getReferenceList](ude_getReferenceList.md "Retrieve a list of all runtime objects referenced by a specified object.")

  * [$ude import symboltable](ude_import_symboltable.md "Import symbol table files into the UXCROSS repository table")

  * [$ude load](ude_load.md "Load a symbol table or Proc listing from a file into a field or variable.")

**Subtopics**

  * Symbol Tables  
Symbol tables contain object references for compiled components, startup shells, global Proc, menus, and panels. This information can be used to generate cross-reference data during compilation. 
  * UXCROSS  
UXCROSS is a repository table that is used to create cross-reference reports. It is populated with information in symbol tables. 
  * Generate and Maintain Cross-Reference Data  
Cross-reference data is maintained in the UXCROSS repository table. Once the UXCROSS table exists, you can use the Cross Reference utility to import information from symbol table files in the working directory or delete cross-reference records from the table.

**Related Information**  

Generate Repository Reports