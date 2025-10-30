[📋 Table of Contents](../toc.md)

---

# [FONTS]

The [FONTS] section defines logical fonts that override those used by default, when printing to PostScript.

Configuration file: |  psdfef.txt (Unix only)  
---|---  
  
[FONTS]  
LogicalFont: FontName PointSize  

## Arguments

  * LogicalFontlogical font name as defined. 

  * FontNamename as defined by the value of FontName as defined in the Adobe Metric Font file, located in the \common\afm directory. For example, Helvetica-NarrowBold.

  * PointSizenumber representing the size of the font in points.

## Description

Use the [FONTS] section to specify font definitions to override the default values defined by the printer driver. 

     [FONTS]
    default:	Helvetica			7
    xfont0:		Courier				10
    xfont0b:	Courier-Bold			10
    xfont0i:	Courier-Oblique			10
    xfont0bi:	Courier-BoldOblique		10
    lfont:		Helvetica			7
    gfp:		Helvetica			7
    label:		Helvetica			7
    buttonfont:	Helvetica			7
    monohuge:	Courier				17
    ...

**Related Information**  

[Font Support for PostScript Output](FontSupport_for_Postscript.md "Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.")