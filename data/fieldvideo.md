[📋 Table of Contents](../toc.md)

---

# $fieldvideo

Return or set the video attributes of the specified field. 

$fieldvideo (Field) = AttributeList

AttributeList = $fieldvideo (Field)

## Arguments

  * Fieldname of the field for which the video properties are set. If omitted, the current field is used.

  * AttributeListattributes to apply; one of:

    * DEFset the default video attributes for the current occurrence. (The default video attributes are determined by the assignment setting $DEF_CUROCC_VIDEO.) 

If AttributeList is omitted, DEF is assumed.

    * NONset no special video attributes for the current occurrence. (In character mode, this means that fields, which appear in inverse by default, appear in normal video; this can create a sort of highlighting effect.) 

    * Uniface list of one or more video attributes, separated by GOLD semi-colon (;).

## Video attributes

Table 1. Video Attribute Codes Attribute Code  |  Description   
---|---  
BLI |  Blinking   
BOR |  Border   
BRI |  Bright   
HLT |  Use system highlight color.  ![Note icon](../images/note_icon.gif)Note: This attribute always takes precedence over other video attributes that may be specified.  
INV |  Inverse   
UND |  Underline   
COL=_n_ |  Set color to color code n, the sum of the color numbers for foreground and background.   
  
## Return Values

None. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

You can use $fieldvideo to dynamically set the video attributes of Field for the current occurrence. You can use color coding to highlight dangerous or slow choices, or to highlight fields which contain data that requires urgent processing. 

To set the video properties as data is read, place the $fieldvideo statement for the field after the read statement in the Read trigger. 

The structure editor function ^CLEAR also resets the field video attributes. Since the structure editor function ^RETRIEVE carries out an implicit ^CLEAR, this also resets field video attributes. 

![Note icon](../images/note_icon.gif)Note: By default, video attributes set with the Proc instruction $fieldvideo override the attributes set by $ACTIVE_FIELD. To have $ACTIVE_FIELD take precedence over $fieldvideo, set the $ACTIVE_FIELD_FIRST assignment setting to true. 

## Example: Using $fieldvideo

The following example loops through all the occurrences to find whether the name the user entered exists. If it does not, the $fieldvideo function is used to highlight the incorrect name. F2. E1 is a character string field containing a name. 

     ; field : NAMEDUMMY.E1
    ;trigger Detail
    if (F2.E1 != NAMEDUMMY)
       $curOcc$ = $curocc
       $name$ = NAMEDUMMY
       $counter$ = 1
       repeat
          setocc "E1",$counter$
          $counter$ = ($counter$ + 1)
       until ((F2.E1 = $name$) | ($status < 0))
       if ($status < 0)
          message "%%$name$ not available."
          setocc "E1",$curOcc$
          $fieldvideo (NAMEDUMMY) =  "BRI;UND;BLI"
          $prompt = NAMEDUMMY.E1
          return (0)
       endif
    endif
    $prompt = F2.E2
    ; end trigger

Table 2. History Version |  Change  
---|---  
9.1.01 |  Introduced  

**Related Information**  

Video Attributes

$ACTIVE_FIELD

[$ACTIVE_FIELD_FIRST](ACTIVE_FIELD_FIRST.md "Enable the video attributes defined by $ACTIVE_FIELD to take precedence over those set by $fieldvideo and fieldvideo.")

$DEF_VIDEO

[$curoccvideo](curoccvideo.md "Set or return the video properties for fields of the current occurrence.")

[fieldvideo](fieldvideo.md "Sets the video attributes of the specified field.")