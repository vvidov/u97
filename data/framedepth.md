[📋 Table of Contents](../toc.md)

---

# $framedepth

Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion

$framedepth{(Frame)} 

## Parameters

Frameframe name; optional; can be a literal name, a string, or a variable, function, parameter or indirect reference to a field containing the name. If omitted, the current frame is used. 

## Return Values

Number of lines painted for the specified frame. 

## Use

Allowed in presentation components (and in service components that are not self-contained). 

## Description

The function $framedepth allows you to determine how many lines are needed to print a frame. The function cannot take into consideration any vertical expansion that might occur when the frame is printed at run time; the value returned is the number of lines that have been painted on the component. 

When you add $totlines, $framedepth(HEADER), and $framedepth(TRAILER), the result is the full page depth, excluding top and bottom margins. 

![Note icon](../images/note_icon.gif)Note: It is usually easier to set the Print Frame on Same Page property of an entity or named area frame. 

The following example shows how a page feed can be produced when the depth of a frame is greater than the lines remaining on the page: 

    ; trigger: Occurrence Gets Focus
    ; entity : CUSTOMER
    
    if ($lines < $framedepth(INVOICE))
       eject
    endif

**Related Information**  

$lines

$occdepth

$totlines