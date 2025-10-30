[📋 Table of Contents](../toc.md)

---

# /nodebug

Specify that a compiled startup shell or component cannot be debugged.

/nodebug

## Used With

  * [/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.")

  * [/app](app.md "Compile startup shells.")

  * [/esv](esv.md "Compile Uniface entity service components.")

  * [/frm](frm.md "Compile Uniface form components.")

  * [/rpt](rpt.md "Compile Uniface report components.")

  * [/ssv](ssv.md "Compile Uniface session service components.")

  * [/svc](svc.md "Compile Uniface service components.")

## Description

Use the /nodebug subswitch when compiling startup shells or components to specify that they cannot be debugged until they are recompiled with debugging enabled, that is, without the /nodebug command line switch.