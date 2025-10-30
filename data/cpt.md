[📋 Table of Contents](../toc.md)

---

# /cpt

Compile all components, including forms, reports, server pages, services, entity services, and session services.

/cpt {/aft=DateTime} {/bef=DateTime} {Component} 

## Switches

/aft= or /bef=

## Parameters

Componentname of the component to compile; if omitted, all components are compiled (after considering any subswitches). You can use wildcard characters to specify a group of components. 

## Use With

idf.exeUniface Development Environment

## Description

The location of compiled objects is determined by the $RSO path.

The /cpt command is equivalent to using /frm, /rpt, /usp, /svc, /esv, and /ssv.

**Related Information**  

Standardized Directory Structure

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")