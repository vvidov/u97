[📋 Table of Contents](../toc.md)

---

# /lib

Compile global Procs and variables in a library. 

/lib {/aft=DateTime} {/bef=DateTime} {Library} 

## Switches

/aft= or /bef=

## Parameters

Libraryname of the library containing the global Procs and variables to compile; if omitted, all libraries are compiled. Use wildcard characters to specify multiple libraries.

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled objects is determined by the $RSO pathin resource files ((\RSO\prc\Proc@Library.prc  and \RSO\prc\$$REGISTER@Library.prc ), or in UOBJ.TEXT. 

**Related Information**  

[Global Proc](GlobalProcScript.md "Global Proc modules provide common functionality that can be invoked from any application component at runtime.")

Variables