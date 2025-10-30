[📋 Table of Contents](../toc.md)

---

# /app

Compile startup shells. 

/app {/inf | /war} {/lis{=2} {/sym} } {/asv} {/aft=DateTime} {/bef=DateTime} {/nodebug} {StartupShell} 

## Switches

  * /inf

  * /war

  * /lis

  * /sym

  * /aft= or /bef=

  * /nodebug

## Parameters

StartupShellname of the startup shell to compile; if omitted, all startup shells are compiled (after considering any subswitches). Use wildcard characters to specify multiple startup shells. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled startup shells (files with the .aps extension) is determined by the $RSO path. 

Use the /inf, /war, and /lis subswitches to increase the amount of information displayed when compiling. 

Use the /nodebug subswitch to specify that the compiled startup shell(s) cannot be debugged.

**Related Information**  

Startup Shells