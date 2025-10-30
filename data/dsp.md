[📋 Table of Contents](../toc.md)

---

# /dsp

Compile dynamic server pages. 

{/dsp} {/inf | /war} {/lis{=2}}} {/ext}

        {/aft=DateTime} {/bef=DateTime} {ServerPage}

## Switches

  * /inf

  * /war

  * /lis

  * /ext

  * /aft= or /bef=

## Parameters

ServerPagename of the server page to compile; if omitted, all server pages are compiled (after considering any subswitches). Use wildcard characters to specify multiple server pages. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled server pages (files with a .usp extension) is determined by the $RSO path.

By default, /dsp displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Compile all Uniface server pages: 

    /dsp *

Compile all server pages with names ending with INQ: 

    /dsp *inq

**Related Information**  

Static Server Pages