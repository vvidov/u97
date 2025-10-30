[📋 Table of Contents](../toc.md)

---

# /sym

Specify whether object references are generated during compilation, and where they are located.

/sym=0  |  1  |  2  |  3

## Parameters

Value | Meaning  
---|---  
0 | Do not store object references during compilation  
1 | Store object references in symbol table files in the working directory  
2 | Generate cross-reference data to the UXCROSS repository table from internal object references  
3 | Store object references to symbol table files and generate cross-reference data in the UXCROSS repository table  
  
## Use with

  * [/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.")

  * [/app](app.md "Compile startup shells.")

  * [/cpt](cpt.md "Compile all components, including forms, reports, server pages, services, entity services, and session services.")

  * [/esv](esv.md "Compile Uniface entity service components.")

  * [/frm](frm.md "Compile Uniface form components.")

  * [/lib](lib.md "Compile global Procs and variables in a library.")

  * [/men](men.md "Compile menu bars, menus, and menu items.")

  * [/obj](obj.md "Compile global objects.")

  * [/pan](pan.md "Compile panels.")

  * [/rpt](rpt.md "Compile Uniface report components.")

  * [/ssv](ssv.md "Compile Uniface session service components.")

  * /usp

## Description

Use this switch to override the value of the $SYMBOL_TABLE assignment setting.

**Related Information**  

[$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.")