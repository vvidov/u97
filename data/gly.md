[📋 Table of Contents](../toc.md)

---

# /gly

Compile glyphs. 

/gly {/aft=DateTime} {/bef=DateTime} {Library} 

## Switches

/aft= or /bef=

## Parameters

Libraryname of the library containing the objects to compile; if omitted, all glyphs are compiled. Use wildcard characters to specify multiple libraries.

## Use With

idfDevelopment Environment

## Description

The location of compiled glyphs is determined by the $RSO pathin resource files (\gly\Glyph@Library@Language@Class.gly ), or in UOBJ.TEXT. 

**Related Information**  

[Glyphs](GLYPH_OVERVIEW.md "Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on.")