[📋 Table of Contents](../toc.md)

---

# [background] and [foreground]

The [background] and [foreground] sections determine how Uniface video attributes are mapped to Uniface index colors. Each section defines four sets of eight colors, each specified as an RGB (red, green, or blue) value. 

## Description

The color of an object consists of a foreground and a background color and each setting is taken from its own section. The combined state of the bright and blink video attributes determines the color set that is used. The color number (0 through 63) determines which color of each set is used. 

When specifying colors, foreground colors are mapped to the nearest color that can always be displayed as a solid color by the current display device. This limits your choice to the 16 or 20 colors in some Microsoft Windows system palettes. 

The settings in the [background] and [foreground] sections may be ignored when displaying forms and widgets if COLORZERO and SYSTEMCOLORS are set.

Table 1. Default Uniface Color Settings Color  |  Foreground Color  |  Background Color   
---|---|---  
System default  |  0  |  0   
Blue  |  8  |  1   
Green  |  16  |  2   
Cyan  |  24  |  3   
Red  |  32  |  4   
Purple  |  40  |  5   
Yellow  |  48  |  6   
White  |  \-  |  7   
Black  |  56  |  \-   
  
## Settings

  * [Normal](NORMAL.md "Specifies the foreground or background color \(as determined by the .ini file section\) used to display the Uniface Normal screen attribute.")

  * [Bright](BRIGHT.md "Specifies the foreground or background color \(as determined by the .ini file section\) used to display the Uniface bright screen attribute.")

  * [Blink](BLINK.md "Specifies the foreground or background color \(as determined by the .ini file section\) used to dispaly the Uniface blink attribute.")

  * [BrightBlink](BRIGHTBLINK.md "Specifies the foreground or background color \(as determined by the .ini file section\) used to display the brightblink Uniface screen attribute.")

For example:

    [foreground]
    normal=0,0,0, 0,0,255, 0,255,0, 0,255,255, 255,0,0, 255,0,255, 255,255,0, 0,0,0
    bright=128,128,128, 0,0,128, 0,128,0, 0,128,128, 128,0,0, 128,0,128, 128,128,0, 128,128,128
    blink=255,255,255, 192,192,192, 0,255,0, 0,255,255, 255,0,0, 255,0,255, 255,255,0, 255,255,255
    brightblink=128,128,128, 0,0,128, 0,128,0, 0,128,128, 128,0,0, 128,0,128, 128,128,0, 128,128,128
    
    [background]
    normal=192,192,192, 0,0,255, 0,255,0, 0,255,255, 255,0,0, 255,0,255, 255,255,0, 255,255,255
    bright=192,192,192, 0,0,255, 0,255,0, 0,255,255, 255,0,0, 255,0,255, 255,255,0, 255,255,255
    blink=0,0,255, 0,0,255, 0,0,255, 0,0,255, 0,0,255, 0,0,255, 0,0,255, 0,0,255
    brightblink=0,255,255, 0,255,255, 0,255,255, 0,255,255, 0,255,255, 0,255,255, 0,255,255, 0,255,255

**Related Information**  

[Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")

[Uniface Index Colors](UnifaceColors.md "Uniface index colors are combinations of foreground an background colors that are identified by a color code, a number from 0 to 63.")

[ColorZero](COLORZERO.md "Enables the use of default system colors as the foreground and background colors for objects on forms.")

[SystemColors](SYSTEMCOLORS.md "Enables the use of default system colors as the foreground and background colors in forms.")