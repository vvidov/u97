[📋 Table of Contents](../toc.md)

---

# Define Include Proc

Define Proc code that you can include anywhere you can write Proc, that is, in any trigger, in any Proc module, in the development environment. 

An include Proc is a precompiler directive. At compile time, the include directive is replaced by the generated code and the completed code is passed to the compiler. 

To insert an include Proc in your code, use the following compiler directive: 

#include LibraryName.ProcName

A new or updated Include Proc is automatically compiled when it is stored. If Uniface detects errors in the code, you must correct the error or comment out the incorrect code. 

## Fields

  * Include Proc [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * DetailsProc code for the Include Proc module that you are defining. 

**Related Information**  

[Include Proc](IncludeScript.md "Include Procs are named fragments of Proc that are copied into other Proc during compilation, at the point where they are referenced.")

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")