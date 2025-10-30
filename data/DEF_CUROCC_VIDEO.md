[📋 Table of Contents](../toc.md)

---

# $DEF_CUROCC_VIDEO

Set the default video characteristics for fields of the current occurrence. 

$DEF_CUROCC_VIDEO {=} Attribute{,AttributeN,...} 

## Arguments

Attributevideo attribute code. When combining video attributes, you can enclose them in parentheses:

     $DEF_CUROCC_VIDEO (BRI,UND)

Table 1. Video Attribute Codes Attribute Code  |  Description   
---|---  
BLI |  Blinking   
BOR |  Border   
BRI |  Bright   
HLT |  Use system highlight color.  ![Note icon](../images/note_icon.gif)Note: This attribute always takes precedence over other video attributes that may be specified.  
INV |  Inverse   
UND |  Underline   
COL=_n_ |  Set color to color code n, the sum of the color numbers for foreground and background.   
  
## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

$DEF_CUROCC_VIDEO sets the default video attributes for fields of the current occurrence in a form. In addition, it sets the value of the DEF parameter used with the curoccvideo and $curoccvideo Proc instructions. (You cannot test or change the value for $DEF_CUROCC_VIDEO in Proc code.) 

In GUI environments, if $DEF_CUROCC_VIDEO is not defined, fields of the current occurrence are shown in inverse. In character mode, they are shown in normal video (no inverse). 

![Note icon](../images/note_icon.gif)Note:  In the Development Environment, the developer preference Active Occurrence Color overrides the $DEF_CUROCC_VIDEO setting. 

By default, fields of the current occurrence in a form are not highlighted. Use the assignment setting $CUROCC_VIDEO to highlight the current occurrence in all application forms. Use the curoccvideo Proc instruction to selectively enable the highlighting of the current occurrence for selected forms. 

If the video attribute is HLT, and the system highlight color is the same as the color used by Windows to highlight text selected in an edit box, the difference between selected and non-selected text will not be visible to the user. In this case, you can define a different color combination using the $CUROCC_VIDEO_HLT assignment setting. 

## Example: Using $DEF_CUROCC_VIDEO

To make the fields of the current occurrence appear with white letters on a blue background, determine the color number by adding 56 (white foreground) and 1 (blue background). This will be the default setting when it is enabled with the setting $CUROCC_VIDEO or the Proc instruction curoccvideo: 

     $DEF_CUROCC_VIDEO COL=57

**Related Information**  

Video Attributes

[$CUROCC_VIDEO](CUROCC_VIDEO.md "Enable highlighting of current occurrence in all form components.")

[$curoccvideo](curoccvideo.md "Set or return the video properties for fields of the current occurrence.")

[curoccvideo](curoccvideo_1.md "Set the video properties for fields of the current occurrence.")