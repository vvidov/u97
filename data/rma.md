[📋 Table of Contents](../toc.md)

---

# /rma

Start the Deployment Environment, or compile the specified components if you have no license for the Development Environment. 

/rma {/asn} {/all} {/app} {/ceo} {/con} {/cpy} {/dev} {/frm} {/gly} {/imp} {/lib} {/men} {/mes} {/obj} {/pan} {/rpt} {/sig} {/tra} {/usp} {/who}

## Switches

  * [/asn](asn.md "Specify the assignment file used by the application.")

  * [/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.")

  * [/app](app.md "Compile startup shells.")

  * [/ceo](ceo.md "Compile entity collection operations and occurrence operations.")

  * [/con (and /anm)](con_anm.md "Analyze application models and create entity descriptors.")

  * [/cpy](cpy.md "Copy data from one DBMS to another.")

  * [/dev](dev.md "Compile device translation tables.")

  * [/dsp](dsp.md "Compile dynamic server pages.")

  * [/esv](esv.md "Compile Uniface entity service components.")

  * [/frm](frm.md "Compile Uniface form components.")

  * [/gly](gly.md "Compile glyphs.")

  * [/imp](imp.md "Import an application export file.")

  * [/lib](lib.md "Compile global Procs and variables in a library.")

  * [/men](men.md "Compile menu bars, menus, and menu items.")

  * [/mes](mes.md "Compile global messages, help texts, and language setups.")

  * [/obj](obj.md "Compile global objects.")

  * [/pan](pan.md "Compile panels.")

  * /rpt

  * /sig

  * /ssv

  * /svc

  * /tra

  * /usp

  * /who

## Description

You must use this switch to compile objects if you do not have a license for the Development Environment. 

Before using this switch, ensure that the database servers to which the Uniface system paths point ($IDF, $UUU, $SYS, $RSO) are running.

**Related Information**  

Uniface Deployment Environment