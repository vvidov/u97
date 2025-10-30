[📋 Table of Contents](../toc.md)

---

# /con (and /anm)

Analyze application models and create entity descriptors. 

/con {/inf | /war} {/aft=Datetime} {/bef=Datetime} { {Entity.}Model }

## Switches

  * /inf
  * /war
  * /aft= or /bef=

## Parameters

  * Entityname of an entity in the specified model. If specified, Model must also be specified.

  * Modelmodel name or search profile to use as selector for the modeled entities to analyze; if omitted, all application models are analyzed.

## Use With

idf.exeDevelopment Environment

## Description

The location of entity descriptors is determined by the $RSO pathin resource files (\edc\Entity@Model.edc and \edx\Entity@Model.edx), or in ULANA.DICT. 

Use the /inf and /war subswitches to increase the amount of information displayed when analyzing. 

**Related Information**  

Descriptors