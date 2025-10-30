[📋 Table of Contents](../toc.md)

---

# [printer]

The [printer] section defines the fonts used for printing, and logical printer definitions. 

[printer]  
{Setting {=} Value}  
LogicalFont{=} TypeFace, {CharacterSet,} FontSize, FontStyles  

## Settings

  * [ColorNo](ColorNoTransparency.md "Determines whether the background of labels and widget with the Color property set to No are printed on a transparent background, or a white, non-transparent background.")
  * [LogPrinter](LogPrinter.md "Specifies one or more logical printers for the application. Windows only.")
  * [Registry_Style](REGISTRYSTYLE.md "Controls the position of logical printers in the Microsoft Windows registry.")
  * [DefaultPrinter](DEFAULTPRINTER.md "Specifies that the print destination will be restored to the default printer at the end of a print job.")

## Logical Fonts

  * LogicalFontname of a font definition. The following logical names are reserved by Uniface, but you can also define your own: 

    * font0system font definition. 
    * ButtonFont
    * DiagramFont
    * EditFont
    * FormText
    * GFP
    * Label
    * ListFont
    * ProcboxFont
    * IDFButtonText
    * IDFButtonTextLarge
    * IDFCategories
    * combo
    * debug
    * buttons
    * messagefont
  * TypeFacetype face of a font that is available on the system; for example, Courier New or Arial. The TypeFace definition is sensitive to spaces.

  * CharacterSetoptional character set, for example, Western, Symbol, or Cyrllic. If not specified, the installed character set is used. The CharacterSet definition is sensitive to spaces.

  * FontSizepoint size of the font; for example, 10

  * FontStylesone or more of the following styles, separated by spaces:

    * regular
    * bold
    * italic
    * underline

The bold, italic, and underline styles take precedence over regular. Thus, if both bold and regular are listed in the definition, bold is used in the representation.

## Description

There are separate sections for screen and printer fonts, because a font that is suitable for the screen can print very slowly if it does not match exactly with a built-in printer font. By default, Uniface uses the same logical fonts for displaying and printing. However, these logical fonts are mapped to different physical fonts. 

For enhanced printing, you can specify logical to physical font mappings in the [printer] section. If you want to use a particular physical font for displaying information, and another font for printing, define the same logical font in each section, but use a different physical font in each mapping. 

If you want true WYSIWYG (what you see is what you get), you should make font definition in both sections identical. 

## Changing Font Definitions

Changing the physical font or font size can result in unattractive form layouts that are too small for the data. This can occur if you change the font0 definition, or if you specify large font sizes. 

The font0 definition is used to display the Font 0 meta character set and it determines the size of character cells in form and report layouts, menus, buttons, and panels. Changing the font0 definition can result in form layouts that do not fit the designed layout. For example, if you change the font size there may not be enough space available on the form to accommodate the larger character cells. 

Specifying very large fonts can also produce unattractive results because all characters are positioned and clipped in a fixed-size grid determined by the character cell, as defined by font0. 

## Example: Font Definitions

  * Multiple font styles: 
        
        Label=Arial,Western,8,bold italic 

  * No character set specified: 
        
        SerifMedium=Times New Roman,10,regular

  * Example Western Font:
        
        font0=Courier New,Western,9,regular

  * Example Unicode font:
        
        UnicodeFont=Arial Unicode MS,Western,10,regular

  * Example Barcode font
        
         BarcodeFont=Code 2 of 5 interleaved,Symbol,24,regular

**Related Information**  

[usys.ini](usys_ini.md "The usys.ini file is the default initialization file for Uniface applications.")

[Define a Logical Printer](settingUpPrinter.md "On Windows, you can define a logical printer, which is a named collection of printer settings for a physical printer. You can define more than one logical printer for the same physical printer.")