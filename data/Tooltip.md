[📋 Table of Contents](../toc.md)

---

# Tool Tip

The Tool Tip widget property determines whether a tool tip is displayed when the cursor hovers over the command button or an enabled polygon. This property can only be used if the field contains a glyph. 

Attribute |  Value  
---|---  
Physical Property Name| ToolTip  
Property Type| boolean  
Dynamic?| Yes  
Default value| True  
  
## Description

The tool tip text is defined as a text message with the same name as the glyph. This message can be up to 1024 characters in length.

If selected (True), the tool tip is displayed.

If cleared (False), no tool tip is displayed (Default).

## Command Button

For command buttons, this property is supported only when Representation is set to Uniface. 

If the Tool Tip Text property is specified, it takes precedence over Tool Tip.

If the Auto Label property is True, and there is an associated label, no tool tip is displayed, even if Tool Tip is True.

## Map

If no message exists, the polygon's tag title is used by default. 

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor."), including Uniface Button and Header Button

  * [Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.")

**Related Information**  

[Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.")

[Auto Label](AUTOLABEL_AutoLabel.md "The Auto Label widget property determines whether the label for the command button is automatically updated when a new glyph is loaded.")

[Representation](REPRESENTATION_1.md "The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system.")