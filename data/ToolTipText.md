[📋 Table of Contents](../toc.md)

---

# Tool Tip Text

The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget. 

Attribute |  Value | Description  
---|---|---  
Physical Property Name| ToolTipText|    
Property Type| string|    
Dynamic?| Yes|    
Default value| None|    
 | Valid Value|  String up to a maximum of 1024 bytes.   
  
## Description

The tooltip is displayed when the cursor hovers over the field. Tooltips can be displayed in non-modal forms, and in modal forms that have focus. No tool tip is shown on disabled forms (such as a modal form that has opened another form). They can only be displayed when Uniface is active. 

![Note icon](../images/note_icon.gif)Note: Uniface takes the current MS Windows desktop settings for Tool Tips. To display Unicode characters, this property must be set to a Unicode font, for example Arial Unicode MS. 

## Setting in Proc

You can set the value of the property in Proc using the $properties or $fieldproperties functions.

If you set the ToolTipText property with $properties, every occurrence of the field shows the same tool tip. If you set it with $fieldproperties, the tool tip is only shown on the current occurrence. 

To ensure that the desired occurrence is the current one, use setocc prior to $fieldproperties, for example during initialization (when retrieving data) or when the user performs an action (such as clicking a button). setocc does not switch the focus, so no triggers are fired, which could interfere with displaying tool tips.

![Note icon](../images/note_icon.gif)Note: It is not possible to change tool tip text if the Proc engine has no implicit focus, for example, if the focus is set to a painted field and the user just moves the mouse over different fields without clicking nor pressing any thing. 

## Applies to

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")takes precedence over a tool tip defined using the Tool Tip property

  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Spin Button](Spin_button.md "The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment.")