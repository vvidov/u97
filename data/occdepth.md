[📋 Table of Contents](../toc.md)

---

# $occdepth

Return the depth of the painted occurrence. 

$occdepth{(Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Number of lines drawn for the specified occurrence. 

## Use

Allowed in form and report components (and in service components that are not self-contained). 

## Description

The $occdepth allows you to test how many lines are needed to print an occurrence of the specified entity. This function cannot take into consideration any vertical expansion that might occur when the frame is printed at run time. 

![Note icon](../images/note_icon.gif)Note: It is usually easier to set the Print Occurrence on Same Page property of an entity or named area frame. 

The following example shows how to use $occdepth to determine whether there is enough space left on a page to print an occurrence: 

    ; trigger: Occurrence Gets Focus
    if ($lines < $occdepth)
       eject
    endif

**Related Information**  

[$framedepth](framedepth.md "Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion")