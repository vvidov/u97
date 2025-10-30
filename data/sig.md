[📋 Table of Contents](../toc.md)

---

# /sig

Compile component signatures. 

/sig {/aft=DateTime} {/bef=DateTime} {/inf | /war} 

## Switches

  * /aft= or /bef=

  * /inf

  * /war

## Use With

idf.exeDevelopment Environment

## Description

Component signatures are generated and compiled when components (forms, services, and reports) are compiled. Use the /sig switch if it is necessary to recompile the signatures without recompiling the corresponding component. 

The location of compiled signatures is determined by the $RSO pathin resource files (sig\Component.sig), or in ULANA.DICT.

**Related Information**  

[Signatures](Signatures.md "A Uniface signature describes the remote interface of a component. The interface enables other components to address the component without knowing anything about the implementation. This allows components of different origin to communicate through their respective interfaces.")