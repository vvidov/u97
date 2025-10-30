[📋 Table of Contents](../toc.md)

---

# Transparency

Determines whether the widget is transparent so that the underlying color or image of the form or entity is visible.

"Transparency=False | True"

Value  |  Description  
---|---  
False (default)  |  Widget is displayed using the widget's background color.   
True |  Widget is displayed with transparent background, so the color or image on the underlying form or entity is visible  
  
## Usage

Dynamic? |  Yes for widgets; No for labels  
---|---  
Supported in Grid? |  No  
Dependencies: |  None  
  
## Descriptions

When Transparency is True, the Background Color of the widget or label is ignored, and the underlying color or image is displayed. 

## Edit Box

When Transparency is True, the performance may be slower because each time a user enters a character or the focus changes, the window is redrawn to display the widget content.

![Note icon](../images/note_icon.gif)Note: For this reason, it is best to use this property only if the widget overlaps a background image. Otherwise, just rely on the Background Color property.

If the field value is longer than the field size and Alignment is set to right or center , the contents are left-aligned and will not be scrolled.

## Check Box

For the Check Box widget, the associated label is transparent, so the background is not painted.

## Label 

For labels, setting Transparency=True is useful when a label is on top of an image or is part of a line frame.

In character mode (CHUI), this property has no effect. To have the label appear transparent, set the background color of the label to the background color of the parent widget or entity. 

## Setting in Proc

This property can be set in Proc for widgets, but not for labels.

## Applies To

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")
  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")
  * [Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.")
  * [Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.")
  * [Picture](Picture_1.md "The picture widget displays an image.")
  * [Label](Label.md "A label object displays text on a component.")