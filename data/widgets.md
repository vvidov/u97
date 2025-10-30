[📋 Table of Contents](../toc.md)

---

# Widgets

Specifies the logical widgets that appear on the Component Editors Tool Palette, rather than on the palettes drop-down list of available widgets. 

Widgets=all | WidgetNames

## Arguments

  * alladds all widgets to the Tool Palette and disables the Widgets tool in the Tool Palette

  * WidgetNamescomma-separated list of logical widget names

Default value:  | None  
---|---  
File section:  |  [[gfp]](_GFP__1C95A114E083A9BC6AB9AA2E11FB874E.html "The \[gfp\] section contains control settings used by the Component Editor.")  
  
## Description

The All setting is not used by default; you must specify the option after you have installed Uniface. 

![Note icon](../images/note_icon.gif)Note: If a logical widget name contains underscores, for example, Custom_Edit_Box, it is not added to the Tool Palette itself. It is only availble via the drop-down list.

**Related Information**  

Logical and Physical Widgets