[📋 Table of Contents](../toc.md)

---

# /aft= or /bef=

Compile objects modified after and/or before the date specified.

{/aft=DateTime} {/bef=DateTime}

## Used With

  * [/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.")
  * [/app](app.md "Compile startup shells.")
  * [/con (and /anm)](con_anm.md "Analyze application models and create entity descriptors.")
  * [/cpt](cpt.md "Compile all components, including forms, reports, server pages, services, entity services, and session services.")
  * [/dev](dev.md "Compile device translation tables.")
  * [/dsp](dsp.md "Compile dynamic server pages.")
  * [/dtd](dtd.md "Compile DTD objects.")
  * [/frm](frm.md "Compile Uniface form components.")
  * [/gly](gly.md "Compile glyphs.")
  * [/lib](lib.md "Compile global Procs and variables in a library.")
  * [/men](men.md "Compile menu bars, menus, and menu items.")
  * [/mes](mes.md "Compile global messages, help texts, and language setups.")
  * [/obj](obj.md "Compile global objects.")
  * [/pan](pan.md "Compile panels.")
  * [/rpt](rpt.md "Compile Uniface report components.")
  * [/sig](sig.md "Compile component signatures.")
  * [/svc](svc.md "Compile Uniface service components.")
  * [/tra](tra.md "Compile keyboard translation tables.")
  * [/usp](usp.md "Compile static server pages.")

## Description

Use the /aft= and/or /bef= subswitches to compile objects that have been modified after and/or before the date provided. The DateTime parameter should have the following format: 

dd-mm-yyyy:hh:nn:ss

All the separators are optional; all the digits must be present.