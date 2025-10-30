[📋 Table of Contents](../toc.md)

---

# [postscript]

The [postscript] section defines logical fonts that override those used by default when printing to PostScript on Windows.

Configuration file: |  usys.ini (Windows only)  
---|---  
  
[postscript]  
LogicalFont=FontName,PointSize  

## Arguments

  * LogicalFontlogical font name as defined in the [screen] section of usys.ini. 

  * FontNamename of a font for which an Adobe Metric Font file (.afm) is available in \common\afm. The following fonts are available by default: Courier, Helvetica, and Times-Roman, as well as the variations Bold, Oblique, and BoldOblique. For example, Helvetica-BoldOblique. 

  * PointSizenumber representing the size of the font in points.

![Note icon](../images/note_icon.gif)Note:  It is possible to use font definitions that have the same format as the [screen] font definitions (for example, Label=Courier,Western,8,regular) but the language and style definitions (western and regular) are ignored.

## Description

By default, the [postscript] section is not needed and is not present in the default usys.ini file. Add it only to specify font definitions to override the driver default values. These are the same as those defined in the [screen] section of usys.ini.

be aware of the effect this can have on your output. 

![Note icon](../images/note_icon.gif)Note: To configure PostScript fonts on Unix, use the [FONTS} section of the psdef.txt file. 

     [postscript] 
    Label=Times_Bold,12

**Related Information**  

[Font Support for PostScript Output](FontSupport_for_Postscript.md "Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.")

[[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.")

[psdef.txt](psdef_txt.md "The psdef.txt file is a configuration file for PostScript printing on Unix platforms.")