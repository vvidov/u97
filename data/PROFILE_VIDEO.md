[📋 Table of Contents](../toc.md)

---

# $PROFILE_VIDEO

Set the video attributes for profile characters in unifields. 

$PROFILE_VIDEO {=} VideoAttribute{,VideoAttributeN,...} 

## Arguments

VideoAttributevideo attribute code. For more information, see Video Attributes. To define more than one video attribute for each argument, separate them with commas and enclose them in parentheses.

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$PROFILE_VIDEO sets the video attributes for profile characters that appear in unifields. 

## Example: $PROFILE_VIDEO

    $PROFILE_VIDEO = (UND,BOR)

To make the active field appear with white letters on a blue background, determine the color number by adding 56 (white foreground) and 1 (blue background): 

    $PROFILE_VIDEO COL=57