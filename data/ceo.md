[📋 Table of Contents](../toc.md)

---

# /ceo

Compile entity collection operations and occurrence operations. 

/ceo { /inf | /war} { /lis{ =2}} { /aft=DateTime} { /bef=DateTime} { Entity.}{Model}} 

## Switches

  * /inf
  * /war
  * /lis
  * /aft= or /bef=

## Parameters

  * Entityname of an entity in the specified model. If specified, Model must also be specified.

  * Modelmodel name or search profile to use as selector for the modeled entities to analyze; if omitted, all application models are analyzed.

## Use With

idf.exeUniface Development Environment

## Description

By default, /ceo displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis sub-switches to increase the amount of information displayed. 

## Example: /ceo

The following example compiles all entity operations changed since 15 September 2016: 

     /ceo  /aft=15-09-2016

The following example compiles all entities beginning with ORD in models starting with S,

     /ceo ord*.s*