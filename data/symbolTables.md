[📋 Table of Contents](../toc.md)

---

# Symbol Tables

Symbol tables contain object references for compiled components, startup shells, global Proc, menus, and panels. This information can be used to generate cross-reference data during compilation. 

Symbol tables are always available during compilation, so they can be used to generate cross-reference data directly in the UXCROSS data, or they can be written to files in the working directory, and later imported into the UXCROSS table. Use the [$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.") assignment setting or /sym command line switch to determine this behavior.

Symbol table files are written to the Uniface working directory (by default, \project) and use the naming conventions used for application resources , with the addition of SYM in the extension. For example:

    APPLICATION.APSSYM
    COMPONENT.CPTSYM
    CENTRALPROC@LIBRARY.CPRSYM
    MENU@LIBRARY@LANGUAGE.MENSYM

Each symbol table contains an associative list of objects referenced by components and Proc code. The objects include models, entities, fields, components, Proc modules, global objects, files, and parameters. For a complete list, see [Objects Included in Symbol Tables](objectsIncludedInSymbolTables.md "Each symbol table contains an associative list of objects referenced by components and Proc code. The objects include models, entities, fields, components, Proc modules, global objects, files, and parameters.").

Each object reference in a symbol table provides information about the object itself and where it is referenced, including the line number and source (trigger, include Proc, or local proc), field, entity, model, and component. For details, see [Object References in Symbol Tables](objectReferencesInSymbolTables.md "Each object reference in a symbol table provides information about the object itself and where it is referenced, including the line number and source \(trigger, include Proc, or local proc\), field, entity, model, and component.").

**Subtopics**

  * [Objects Included in Symbol Tables](objectsIncludedInSymbolTables.md)  
Each symbol table contains an associative list of objects referenced by components and Proc code. The objects include models, entities, fields, components, Proc modules, global objects, files, and parameters.
  * [Object References in Symbol Tables](objectReferencesInSymbolTables.md)  
Each object reference in a symbol table provides information about the object itself and where it is referenced, including the line number and source (trigger, include Proc, or local proc), field, entity, model, and component.

**Related Information**  

[Standardized Directory Structure](StandardizedDirectoryStructure.md "Runtime objects are always stored in a fixed directory structure, both when generated during compilation and when packaged in a UAR file for deployment.")

UXCROSS

Generate and Maintain Cross-Reference Data