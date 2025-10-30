[📋 Table of Contents](../toc.md)

---

# /all

Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.

/all {/inf | /war} {/lis{=2} /sym} 

          {/aft=DateTime} {/bef=DateTime} {/nodebug} {Profile} 

## Switches

  * /inf

  * /war

  * /lis

  * /sym

  * /aft= or /bef=

  * /nodebug

## Parameters

Profilename of the object or library (for global objects) to compile; wildcards are llowed. If ommited, all objects are compiled. 

## Use With

idfDevelopment Environment

## Description

The location of the compiled objects is determined by the $RSO path. 

Using /all is equivalent to using the following switches: 

  * /obj Profile (to compile keyboard translation tables, device translation tables, global variables, global Procs, global messages, help texts, glyphs, menu bars, menus, menu items, panels, and language setups). 

  * /sig Profile (component signatures). 

  * /frm Profile(form components). 

  * /svc Profile (service components). 

  * /rpt Profile (report components). 

  * /usp Profile (server pages). 

  * /esv Profile (entity services). 

  * /ssv Profile (session services). 

  * /ceo Profile (entity operations). 

  * /app Profile (startup shells). 

  * /dtd Profile (DTDs). 

Use the /inf, /war, and /lis subswitches to increase the amount of information displayed when compiling. 

Use the /nodebug subswitch to specify that compiled startup shells and components cannot be debugged.

The following command line switch compiles all objects changed since 15 September 2007: 

    /all /aft=15-09-2007

**Related Information**  

Resources Output Path ($RSO)