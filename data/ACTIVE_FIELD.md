[📋 Table of Contents](../toc.md)

---

# $ACTIVE_FIELD

Set the video attributes for the active field. 

$ACTIVE_FIELD {=} _Attribute_{,Attribute,...} 

## Arguments

Attributevideo attribute code. When combining video attributes, you can optionally enclose them in parentheses; for example: 

     $ACTIVE_FIELD = (UND,BOR)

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

The video attributes defined with $ACTIVE_FIELD are enabled only for fields whose Cursor Video property is selected. 

The attributes set with $ACTIVE_FIELD take precedence over those set with $DEF_CUROCC_VIDEO and $CUROCC_VIDEO. 

![Note icon](../images/note_icon.gif)Note: By default, video attributes set with the Proc instruction $fieldvideo or fieldvideo override the attributes set by $ACTIVE_FIELD. To have $ACTIVE_FIELD take precedence, set the $ACTIVE_FIELD_FIRST assignment setting to true. 

## Example: Using $ACTIVE_FIELD

To highlight the active field with the system highlight color, use the HLT attribute: 

     $ACTIVE_FIELD = HLT

To make the active field appear with white letters on a blue background, determine the color number by adding 56 (white foreground) and 1 (blue background): 

     $ACTIVE_FIELD COL=57

**Related Information**  

Video Attributes

Cursor Video

[$ACTIVE_FIELD_FIRST](ACTIVE_FIELD_FIRST.md "Enable the video attributes defined by $ACTIVE_FIELD to take precedence over those set by $fieldvideo and fieldvideo.")

[$CUROCC_VIDEO_HLT](CUROCC_VIDEO_HLT.md "Specifies the combination of colors to use when $curoccvideo or curoccvideo is set to HLT in Proc.")

$DEF_CUROCC_VIDEO

[$fieldvideo](fieldvideo.md "Return or set the video attributes of the specified field.")

[fieldvideo](fieldvideo.md "Sets the video attributes of the specified field.")