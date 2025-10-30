[📋 Table of Contents](../toc.md)

---

# Tab Colors

The Tab Colors widget property defines one or more colors that can be used for the individual tabs. 

Attribute |  Description  
---|---  
Physical Property Name|  TabColors  
Property Type|  string  
Dynamic?|  Yes  
Default value|  None  
Valid value|  Comma-delimited list of one or more colors. Each color can be a web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see [Standard Colors](systemAndWebColors.md "Uniface supports standard color definitions including system colors as defined by the operating system, Web colors defined by the W3C, and RGB \(red-green-blue\) colors expressed in hex or decimal numbers. Any of these color definitions can be used when defining the value of foreground and background colors of components, widgets, panels, and toolbars.").   
  
## Description

When setting Tab Colors, be aware of the following:

  * If no valid colors are defined for Tab Colors, or if it is set to an empty string in Proc, the Windows look and feel is used.

  * Setting Tab Colors causes a heavy tab line to be displayed at the bottom edge of active tab. 

By default, the selected tab is not highlighted. You can use the Active Tab Background Color and Active Tab Foreground Color properties to change the color the active tab, or Active Tab Line Color to change the tab line color under the active tab . 

![Tip icon](../images/tip_icon.jpg)Tip: If you have defined multiple colors for the tabs, the Active Tab Line Color provides a better way to highlight the active tab.

  * The Tab Colors property determines whether the Active Tab Color and Hover Background Color properties are applied.

  * If an image is defined for the tab using (Default Image), the value of Tab Colors and its related properties are ignored.

  * The list can include more or fewer colors than the number of tabs. If the colors in the list are fewer than the number of tabs, the colors are repeated.

## Example: Setting Multiple Tab Colors

The following Proc code defines a group of colors that are used to set the color of the individual tabs:

     $fieldproperties(TAB) = "tabcolors=palevioletred1,olivedrab1,lightskyblue"

Figure 1. Colored Tabs  
![Colored Tabs](../images/tabstrip_colors_repeating.png)

## Applies To

TabEx

**Related Information**  

[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.")

[Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.")

[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.")