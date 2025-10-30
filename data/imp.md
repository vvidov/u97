[📋 Table of Contents](../toc.md)

---

# /imp

Import an application export file. 

/imp {/com=com} {/int=int} {/nos} FileName

## Switches

  * /com

  * /int

  * /nos

## Parameters

FileNamecan be either a literal file name or a wildcard profile. 

## Use With

idfDevelopment Environment

## Description

Import the application export file Filename created with Application Distribution. 

Specify the required file as follows: 

Table 1. Permitted Formats for Filename  Format  |  Description   
---|---  
LiteralName.ext |  The file LiteralName.ext is imported.  _.ext_ is optional, and may have any format that is permitted by the operating system.   
XML:*.ext |  XML files matching the wild card profile are imported.   
TRX:*.ext |  TRX files matching the wild card profile are imported.   
*.ext |  TRX files matching the wild card profile are imported. If XML files match the search profile, an error is generated for each XML file.