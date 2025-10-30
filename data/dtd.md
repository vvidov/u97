[📋 Table of Contents](../toc.md)

---

# /dtd

Compile DTD objects. 

/dtd {/inf|/war} {/aft=datetime} {/bef=datetime} {Model} 

## Switches

  * /inf

  * /war

  * /aft= or /bef=

## Parameters

Modelname of the application model containing the DTDs; if omitted all DTDs are compiled (after considering any subswitches). You can use wildcard characters to specify a group of application models. 

## Use With

idf.exeUniface Development Environment

## Description

The location of compiled DTDs is determined by the $RSO pathin resource files (dtd\Entity@Model.dtd ) , or in ULANA.DICT. (In this case, if a DTD specifies a file name in its properties, compiling the DTD also creates a text file with a .dtd file extension.) 

By default, /dtd displays error messages but no warning messages. (Compiling interactively displays both error and warning messages by default.) Increase the amount of information displayed by using the /inf, and /war subswitches. 

**Related Information**  

[Uniface DTDs](Document_Type_Definition_DTD.md "A Document Type Definition \(DTD\) defines rules for the structure of an XML stream. In Uniface, a DTD is a development object that includes DTD definitions and a default mapping between the elements defined by the DTD and component fields and entities.")