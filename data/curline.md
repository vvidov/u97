[📋 Table of Contents](../toc.md)

---

# $curline

Return the line on which the cursor is positioned in the current field. 

$curline

## Return Values

Line number where the cursor is currently positioned in the Uniface field editor. 

## Use

Allowed in form components (and in service, session service, entity service, and report components that are not self-contained). 

## Description

The $curline function enables you to refer to particular lines of a field. 

This function is valid only in a unifield; it has no effect in widgets. 

The following example uses $curline to provide context-sensitive help. The user positions the cursor on a particular line in the field and activates the Help trigger for that line: 

    ; trigger: Help
    
    help $text("%%$curline%%%_HLP")

**Related Information**  

$curword