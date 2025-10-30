[📋 Table of Contents](../toc.md)

---

# Check Box

The check box widget enables the user to select one of two or three previously defined values. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  CheckBox   
Physical Widget Default Definition:  |  ucheckbox(font=label;fittotext=true)  
Standard Triggers: | 

  * Value Changed activated when a user clicks the check box
  * Detail (Field)activated for a two-state check box if the Use Detail Trigger property is set

Extended Triggers: |  None  
Supported in Grid?: |  Yes  
Supports MSAA?: |  Yes. For more information, see [Accessibility](Accessiblity.md "Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.").  
  
## Description

The Tri-state property determines whether the allowed check box values can be boolean (two states allowed), or tri-state (three states allowed). The possible values of a check box are True or False, and a third state that you can attribute any meaning to (for example, default or undetermined). You can also attribute any meaning you want to the values on and off. 

You can test for the following values of a check box. 

Table 1. Valid Values for Check Boxes Value  |  Description   
---|---  
"0" |  Cleared, meaning FALSE.   
"1" |  Selected, meaning TRUE.   
"" |  Tri-state only: NULL, meaning undetermined.   
  
## Widget Properties

Table 2. Check Box Widget Properties Property |  Physical name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
Foreground Color |  ForeColor |  Yes  
FocusIndicator |  FocusIndicator |  Yes  
Fit to Text |  FitToText |  No  
Inherit Colors |  InheritColors |  Yes  
Label Font |  Font |  Yes  
Mouse Pointer |  Cursor |  Yes  
PopupRect |  PopupRect |  Yes   
Tool Tip Text |  ToolTipText |  Yes  
Transparency |  Transparency |  Yes   
Tri-State |  TriState |  Yes No for CHUI  
Use Detail Trigger |  V52 |  Yes No for CHUI  
[Alignment](Alignment_checkbox.md "Specify the alignment of a check box in character mode") (CHUI only) |  Alignment |  No  
Decoration (CHUI only) |  Decoration |  No  

**Related Information**  

UIState

FocusFlash

[$CHECK_BOX](CHECK_BOX.md "Set the video attributes for a check box in character mode.")