[📋 Table of Contents](../toc.md)

---

# /dev

Compile device translation tables. 

/dev {/aft=DateTime} {/bef=DateTime} {/inf} {Library} 

## Switches

  * /aft= or /bef=
  * /inf

## Parameters

Libraryname of the library containing the objects to compile; if omitted, all device and printer translation tables are compiled. You can use wildcard characters to specify a group of libraries. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled tables is determined by the $RSO pathin resource files (\dvc\DeviceTable@Library.dvc), or in UOBJ.TEXT. 

**Related Information**  

[Device Translation Tables](Device_translation_tables_IS.md "Device translation tables handle output to screens and printers. They map Uniface logical functions onto device functions, making it possible for Uniface to support a wide variety of hardware platforms, including their output devices.")