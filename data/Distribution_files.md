[📋 Table of Contents](../toc.md)

---

# Distribution Files

Distribution files contain the objects needed to build a DOL file for the global objects used by Uniface (classic deployment). For standardized deployment, the global objects are provided as Uniface archive files (UAR) which can be used directly.

The usys.dol file is built from the following distribution files, located in the \common\usys directory of the Uniface installation: 

Table 1. Distribution File Contents For Standardized Deployment |  For Classic Deployment |  Compiled objects   
---|---|---  
usys.uar |  usys.dis |  Global Procs and variables from SYSTEM_LIBRARY; Global Procs and variables, keyboard translation tables, device translation tables, and panels from the USYS library; Language setup for USA language; Messages and help texts, menus and menu bars from the USYS library for the USA language.   
usysappl.uar |  usysappl.dis |  All objects not included in other files, that is, objects not in libraries SYSTEM_LIBRARY and USYS , and not for USA language.   
usysicon.uar |  usysicon.dis |  All glyphs from the USYS library for USA language.   
usyslang.uar |  usyslang.dis |  All objects from the USYS library for lang language.   
  
The language variations are optional, although you need at least one.