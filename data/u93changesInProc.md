[📋 Table of Contents](../toc.md)

---

# Uniface 9.3: Changes in Proc

New Proc instructions have been added and existing Proc has been enhanced. 

Table 1. New Proc Statements and Functions Proc instruction |  Description  
---|---  
[$labelproperties](labelproperties.md "Get and set the text of an attached label.") |  Sets the value of associated labels that are used as column headings in a grid widget.  
[$ude delete](ude_delete.md "Delete a symbol table or Proc listing, or a runtime object on the $RSO path.") |  Deletes a runtime object, symbol table, or Proc listing.   
[$ude exist](ude_exist.md "Check whether a runtime object, symbol table, or Proc listing exists.") |  Checks whether a runtime object, symbol table, or Proc listing exists.   
[$ude load](ude_load.md "Load a symbol table or Proc listing from a file into a field or variable.") |  Loads a symbol table or Proc listing from a file into a field or variable.   
[$ude getReferenceList](ude_getReferenceList.md "Retrieve a list of all runtime objects referenced by a specified object.") |  Retrieves a list of all runtime objects referenced by an object.   
[$ude import symboltable](ude_import_symboltable.md "Import symbol table files into the UXCROSS repository table") |  Imports symbol table files into the UXCROSS repository table  
  
Table 2. Changed Proc Statements and Functions Proc instruction |  Description  
---|---  
[$prompt](prompt.md "Return or set the position for the cursor when the current Proc module ends.") |  If a field is not visible and is given focus by $prompt, it is scrolled into view. This behavior can be switched off by setting the $PROMPT_SCROLL assignment setting to false.  

**Related Information**  

Uniface 9.6: Changes in Proc

Uniface 9.5: Changes in Proc

Uniface 9.4: Changes in Proc

[Uniface 9.2: Changes in Proc](u9201changesInProc.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")