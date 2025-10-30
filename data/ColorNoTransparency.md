[📋 Table of Contents](../toc.md)

---

# ColorNo

Determines whether the background of labels and widget with the Color property set to No are printed on a transparent background, or a white, non-transparent background.

Assignment file: |  Any application initialization file  
---|---  
Section: |  [printer] For more information, see [[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.").  
Default value: |  ""  
  
## Syntax

ColorNo {=} Transparent | ""

## Arguments

  * Transparentprinted background of labels and widgets that have the Color property set to No use the Background Color. If this is not defined, the background of the objects is printed as transparent.

  * ""printed background of labels and widgets follows the default behavior of the object:

    * Labels inherit the index color of the parent entity or form. If the parent entity or form (or both) also have the Color property set to No, the label is printed on a white non-transparent background.

    * Widgets have the Color property set to No, use the Background Color. If this is not defined, the widget is printed on a white non-transparent background.

## Description

Printing labels and widgets with a non-transparent white background is undesirable when the underlying form has a color. To ensure that the background of these objects is transparent, set the ColorNo setting to Transparent. (This setting has no effect on forms and entities with Color set to No, because these are printed with a transparent background by default.) 

You can set ColorNo in the Setup utilityin the Printer tab, choose Print transparent background when Color set to No.

**Related Information**  

Color