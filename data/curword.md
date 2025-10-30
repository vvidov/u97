[📋 Table of Contents](../toc.md)

---

# $curword

Return the word on which the cursor is positioned in the current field. 

$curword

## Return Values

Word on which the cursor is currently positioned. 

## Use

Allowed in form components (and in service, session service, entity service, and report components that are not self-contained). 

## Description

The $curword allows you to refer to a particular word in a field. 

![Note icon](../images/note_icon.gif)Note:  This function is valid only in a unifield; it has no effect in widgets. 

The following example uses $curword to provide context-sensitive help. The user positions the cursor on a particular word in the field and activates the Help trigger for that field: 

    ; trigger: Help
    
    help $text("%%$curword%%%_HLP")

**Related Information**  

[$curline](curline.md "Return the line on which the cursor is positioned in the current field.")