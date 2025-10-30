[📋 Table of Contents](../toc.md)

---

# Output Box

The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.

Table 1. Summary Logical Widget Name: |  Outputbox  
---|---  
Physical Widget: |  uoutputbox  
Triggers: |  None  
Widget Operations: |  addLine,  getContent See Widget Operations  
Supported in Grid? |  No  
  
## Widget Properties

Table 2. Output Box Properties Property |  Physical Name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
Bottom Line |  BottomLine |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  labelfont |  Yes  
[History Size](History.md "Number of lines kept in the widget, expressed as an integer from 1 through 10000.") |  history |  No  
[Output Channel](msgchannel.md "Specifies the information stream to be directed to the output box.") |  msgchannel |  Yes  
Tool Tip Text |  ToolTipText |  Yes  
Vertical Scroll Bar |  VScroll |  Yes  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  No  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   
  
## Description

The output box widget is useful for displaying messages and process output. It can automatically stream information from the Compiler Output channel, Putmess channel, or Message Line channel, as determined by the Output Message property. 

It is also possible to manually add text messages to the output box. To do so, you can do one of the following: 

  * Assign a string to the field value (and then use the show command to synchronize the display)

  * Use the widget operation addLine(), which has the advantage of being immediately (synchronously) processed.

The Uniface line break symbol %%^ is interpreted. For example:

     "This is a veryyyyyyy long line%%^And this comes at the next line"

is displayed as: 

     This is a veryyyyyyy long line
    And this comes at the next line

As text is streamed in, the output box scrolls to display the last line, adding horizontal and vertical scrollbars as necessary. The widget has no awareness of the current linethere is only one active line and that is always the last line. The last line is available in the field value and can be read from Proc. 

The complete content can be read using widget operation getContent.

The output box widget supports Unicode and the standard Uniface field colors. How the color is handled depends on the underlying window system.

Printing is not supported, but you can use the getContent widget operation to copy the content to a variable, which you can then send to a log file or other output.

To clear the widget, clear it's parent entity. 

## Widget Operations

The Output Box widget has widget operations that can be called in Proc to manipulate the contents of the widget, without changing the field's value. To call these operations, use the $widgetoperation with a field handle (obtained by $fieldhandle). For more information, see [$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.").

The Output Box has the following widget operations:

  * addLineadd a string to the Output Box. 

**Syntax:** $fieldhandle(Field)->$widgetoperation("addLine", "LineContent")

  * getContentcopy the current content of the Output Box into a variable (Output). The output consists of a Uniface list in which each item is a line in the Output Box. 

**Syntax:** $fieldhandle(Field)->$widgetoperation("getContent", Output)

## Keys and Macros

The output box widget uses standard keyboard keys for navigation through the data . 

Table 3. Navigation Keys Key |  Action  
---|---  
Up and Down arrows |  Scroll data one line at a time  
Page Up Page Down |  Scroll data one page at a time. (A page is equal to the size of the control.)  
Ctrl+Home |  Move to top of data   
Ctrl+End |  Move to end of data   
  
Table 4. Macros Macro |  Action  
---|---  
^Save  |  Puts the complete content on the clipboard.   
^Zoom |  Zoom field   
^Remfield |  Allows the user to save the data in a UTF8-formatted file.  
  
## Example: Connecting the Output Box to the Putmess Channel

The following code redirects the putmess output to the output box. Whenever code calls the putmess statement, this text is also sent to the Output Box. No additional code required.

     $fieldproperties("OUTPUTBOX_FIELD")="msgchannel=2"

## Example: Procedurally Adding Messages to the Output Box

The following example adds a message to the Output Box using the addLine widget operation:

    entry report
    variables
      handle vHandle
    endvariables
      vHandle = $fieldhandle("OUTPUTBOX_FIELD")
      forentity "MYENT"
        if (FLD1.MYENT > FLD2.MYENT)
          vHandle->$widgetoperation("addLine", "Error: FLD1 is bigger than FLD2")
        endif
      endfor
    end