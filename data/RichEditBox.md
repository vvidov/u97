[📋 Table of Contents](../toc.md)

---

# Rich Edit Box

The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.

Characteristic |  Description  
---|---  
Logical Widget Name: |  RichEditBox  
Physical Widget Default Definition:  |  urtfeditbox(font=editfont;dimmedbackcolor=off;toolbar=font,textcolor,attribute)  
Standard Triggers: |  Value Changed when the field is edited  
Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The rich edit box widget enables you to edit and store RTF data. Data can be inserted into the widget from a number of sources and the user can format the text as bold italic or underline using the keyboard. The widget supports enhanced text manipulation using an integrated toolbar. For example, you can change the font, font size, and color, indent text, and create bulleted lists. You can determine whether the toolbar is displayed and what its contents are using the widget's properties. 

The rich edit box supports the following functionality, with some restrictions:

Functionality |  Description |  Restrictions  
---|---|---  
Keyboard Interaction |  Insert, modify, and find text using native Windows keys and Uniface keyboard functions.  |  If a key combination is used by both Windows and Uniface, the Native Keyboard setting determines which is used.   
Text Formatting |  Apply Bold, Italic, and Underline to text using Ctrl+B, Ctrl+I, and Ctrl+U. |  The Ctrl key combinations can differ per application, depending on the keyboard table and the accelerator key definitions in the .ini file.   
Clipboard |  Insert text and RTF data from the clipboard |  Images are not supported  
Drag and Drop |  Drag text and RTF data into the widget from a Windows source |  Images are not supported  
Undo and Redo |  Undo and redo changes using Ctrl+Z and Ctrl+Y; only if Native Keyboard is set to True. |  To zoom a field, you must use GOLD Z or MACRO "^Zoom".  
Find and Replace |  Find and replace text in the field using the standard Windows dialog boxes. Find functionality can be activated using F8 and Find Next using Shift+F8.  |    
Unicode |  RTF supports the Unicode and can display all different type of chars within one control. |  Tooltips in the toolbar are English only.  
Images |  If images are copied, dragged, or assigned to the Rich Edit Box field, they are ignored. |  Images are not supported  
  
Fields that use the Rich Text Edit widget must have Data Type String and Field Interface Shorthand C*.

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use field syntax codes such as LOW, UPC, and so on for fields that use the Rich Text Edit widget. They are not compatible with RTF data and can result in data loss. 

## Screen vs. Print Fonts

Some fonts that can be used in the rich edit widget must have a different size defined for displaying and printing. For example, the bar-code 39 font cannot be used 1:1 on the printer. 

     ;usys.ini
    [printer]
    barcodefont=bar-code 39,12,regular
    
    [screen]
    barcodefont=bar-code 39, 48

## Assigning and Changing Values

The field value consists of RTF data. Although it is possible to assign plain text to the rich edit box widget, as soon as the data in the field is changed, the data is formatted as RTF. 

For example, assume that the field MyTextField contains the string My name is John. This can be assigned to the rich text field MyRTFField:

     MyRTFField = MyTextField

The data is displayed in the widget using the predefined font and color, which can be set using $fieldproperties or in the widget property form. If the data is edited, it is converted to RTF:

     {\rtf1\ansi\ansicpg1252\deff0\deflang1033{\fonttbl{\f0\froman\fcharset0 Arial;}}
    {\colortbl ;\red0\green255\blue255;}
    \viewkind4\uc1\pard\cf1\f0\fs20 My name is Johnny
    \par }

Although it is technically possible to compare the values of the two fields (for example, if (MyRTFField = MyTextField) ), it can only evaluate to true as long as the rich text field has not been changed. 

## Keyboard Interface

The following Uniface functions are supported by the rich edit box widget. Only those that are specific to this widget or that can be switched using the in particular and the functions which can be influenced by the NativeKey property are listed. All other functions supported by the standard edit widget are also available. 

The last column indicates whether the function can be switched using the NativeKey property, which redirects Ctrl key combinations.

Function |  Description |  Switchable?  
---|---|---  
^REM_FILE |  Save the field content as an RTF file after user has supplied a correct filename |  No  
^INS_FILE |  Insert a text or RTF file, removing existing data from the widget. User has to supply a correct filename  |  No  
^ZOOM  |  Zooms field  |  Yes  Ctrl+Z can be redirected to Undo.  
^QUICK_ZOOM |  Zooms the field to the full screen  |  Yes  
^ACCEPT  |  Terminates zoom mode and accepts changes  |  Yes  Ctrl=A can be redirected to Select All.  
^QUIT  |  Terminates zoom mode and discards changes after confirmation.  |  No  
^FINDREPLACE  |  Starts the Find and Replace dialog box of the widget  |  Yes  Ctrl+H can be redirected to the native Windows function Replace.   
^PROFILE  |  Starts the Find dialog box of the widget  |  Yes  Ctrl+F can be redirected to the native Windows function Find.   
^BOLD  |  Applies Bold formatting to the current selection. If the selection is empty, the character formatting is applied to the insertion point, and the new character format is in effect only until the insertion point changes.  |  No  
^ITALIC  |  Applies Italic formatting to the current selection, as for ^BOLD.  |  No  
^UNDERLINE |  Applies Underline formatting to the current selection, as for ^BOLD.  |  No  
  
## Widget Properties

The rich edit box widget does NOT support the standard color properties for widgets because the text displayed may contain colors that are not visible on the chosen background color. 

Table 1. Rich Edit Box Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes   
Automatic Word Wrap |  WordWrap |  No   
Bottom Line |  BottomLine |  Yes  
[Double-Click](DBLCLK_DoubleClick.md "Determines how Uniface reacts when the user double-clicks in this widget.") |  DblClk |  Yes   
[Dynamic](DYNAMIC_Dynamic.md "Determines how the widget is displayed if the field does not have focus.") |  Dynamic |  Yes   
Extended Auto Select |  XAutoSelect |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No   
[Horizontal Scroll Bar](HSCROLL_HorizontalScrollBar.md "Determines whether a horizontal scroll bar is displayed for this widget.") |  Hscroll |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Multiline](MULTILINE_Multiline.md "Determines whether the data in the widget is displayed on more than one line, and whether carriage returns can be used when entering data.") |  Multiline |  No   
[Native Key](NativeKey.md "Indicates whether to use the key combinations Ctrl+A, Ctrl+F, Ctrl+H, Ctrl+Z and Ctrl+Y activate the native Windows functions Select All, Find, Replace, Undo, and Redo, respectively.") |  NativeKey |  No  
[No Display Character](NODISPLAY_NoDisplayCharacter.md "Specifies the character to be echoed to the screen if the entered text should not be echoed.") |  NoDisplay |  Yes   
Toolbar |  Toolbar |  No  
Vertical Scroll Bar |  Vscroll |  No   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes