[📋 Table of Contents](../toc.md)

---

# /usp

Compile static server pages. 

{/usp} {/inf | /war} {/lis{=2}} {/ext}

        {/aft=DateTime} {/bef=DateTime} {ServerPage} 

## Switches

  * /inf

  * /war

  * /lis

  * /aft= or /bef=

## Parameters

ServerPagename of the server page to compile; if omitted, all server pages are compiled (after considering any subswitches). Use wildcard characters to specify multiple server pages. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled server pages (files with a .usp extension) is determined by the $RSO path.

By default, /usp displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Compile all Uniface server pages: 

    /usp *

Compile all server pages with names ending with INQ: 

    /usp *inq

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")