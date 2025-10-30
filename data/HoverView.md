[📋 Table of Contents](../toc.md)

---

# Hover View

Display the contents of a field in a tool tip when the cursor is positioned over the field.

Attribute |  Value  
---|---  
Physical Property Name:| hoverview  
Property Type:| boolean  
Dynamic?:| Yes  
Default Value:| N  
  
## Description

The Hover View property displays the contents of a Picture or Edit Box widget when the cursor hovers over the field. It is especially useful when used in a grid or multi-occurrence list that contains fields that cannot be completely displayed. 

To control the size of tool tips and how long they are displayed, set properties for tooltip in the [application] section of the usys.ini file. For example:

     [application]
    tooltip = utooltip(maxwidth=200;duration=5)

This sets the width of the tooltip to 200 pixels and displays the tooltip after the cursor has hovered over a field for 5 seconds. 

When Hover View is set on an Edit Box widget, the field contents start to wrap when the maxwidth has been reached. The height of the field is automatically adjusted to fit the text.

When Hover View is set on a Picture widget, the resulting tool tip displays the complete image in a window that has the same aspect ratio as the image.

![Note icon](../images/note_icon.gif)Note: The Hover View property has no effect if the Tool Tip Text property is set.

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * Picture

**Related Information**  

Tool Tip Text

Tooltip