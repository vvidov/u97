[📋 Table of Contents](../toc.md)

---

# Uniface 9.3: Changes in Cross-Reference Functionality

Uniface 9 features a completely new implementation of cross-reference functionality. Both the facilities used to generate and update cross-reference data, and the ways in which the data is stored, have changed.

Table 1. Differences Between Uniface 8 and Uniface 9 Cross-Reference Functionality Feature |  Uniface 8 |  Uniface 9 |  More Information  
---|---|---|---  
Data coverage |  No references for many objects and instructions |  All objects and instructions are included |  [Objects Included in Symbol Tables](objectsIncludedInSymbolTables.md "Each symbol table contains an associative list of objects referenced by components and Proc code. The objects include models, entities, fields, components, Proc modules, global objects, files, and parameters.")  
Data granularity |  Each object reference was only to the trigger level |  Object references include more detailed information about the type objects and the reference goes to the line number in the source |  [Object References in Symbol Tables](objectReferencesInSymbolTables.md "Each object reference in a symbol table provides information about the object itself and where it is referenced, including the line number and source \(trigger, include Proc, or local proc\), field, entity, model, and component.")  
Data storage |  UGCROSS |  UXCROSS |  UXCROSS  
Symbol tables |  |  New mechanism for storing object references that are used to generate cross-reference data. |  [Symbol Tables](symbolTables.md "Symbol tables contain object references for compiled components, startup shells, global Proc, menus, and panels. This information can be used to generate cross-reference data during compilation.")  
Data generation |  /cro Cross-reference data is generated directly during compilation |  /sym=2|3 $SYMBOL_TABLE=2|3 Cross-reference data is generated from symbol tables, either directly during compilation, or imported from symbol table files. This makes it easier and faster to generate and maintain cross-reference data. |  [/sym](sym.md "Specify whether object references are generated during compilation, and where they are located.") [$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.")  
Data maintenance |  /cro |  New utility that enables you to add or delete records in the UXCROSS table as required, based on object profiles |  Generate and Maintain Cross-Reference Data  
Performance |  Noticeably slower performance during compilation  |  Better performance and more flexible control for generating and maintaining cross-reference data |    
  
Uniface 8 cross-reference data is not migrated to the new table. It is a compilation product of the sources rather than a source itself. It needs to be recreated in the new UXCROSS table. Existing data is not deleted, but it is considered to be outdated and is no longer maintained by Uniface.