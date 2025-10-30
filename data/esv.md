[📋 Table of Contents](../toc.md)

---

# /esv

Compile Uniface entity service components. 

/esv {/inf | /war} {/lis{=2}} {/aft=Datetime} {/bef=Datetime} {/nodebug} {EntityService} 

## Switches

  * /inf

  * /war

  * /lis

  * /sym

  * /aft= or /bef=

  * /nodebug

## Parameters

EntityServicename of the entity service to compile; if omitted, all forms are compiled (after considering any subswitches). You can use wildcard characters to specify a group of forms. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled entity services (files with an .esv extension) is determined by the $RSO path.

By default, /esv displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Use the /nodebug subswitch to specify that the compiled component(s) cannot be debugged.

The following example compiles all entity services changed since 15 September 2008: 

    /esv /aft=15-09-2008

**Related Information**  

[Entity Services](entityServiceComponents.md "Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database.")