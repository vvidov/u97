[📋 Table of Contents](../toc.md)

---

# stripattributes

Remove character attributes, frames, and rulers from Source and put the result in Target. 

stripattributes Source, Target

## Parameters

Source, Targetstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string.

## Return Values

The values returned by $status are given in the following table: 

Table 1. Values commonly returned by $status following stripattributes. 

![Note icon](../images/note_icon.gif)Note: The $status values can be logically OR'd to determine a combination of the results.

Value  |  Meaning   
---|---  
0  |  Nothing stripped   
1  |  Attributes stripped.   
4  |  Frames stripped.   
8  |  Rulers stripped.   
  
## Use

Allowed in all Uniface component types.

## Description

stripattributes removes character attributes (bold, italic, and underline), frames, and rulers from Source and puts the result in Target. 

## Example: stripattributes

The following Proc example shows how character attributes are stripped from field UNIFIELD, so the text can be used in field EDITBOX: 

     MYFIELD = "aaabbb"
    stripattributes MYFIELD, EDITBOX ; EDITBOX contains "aaabbb" and the value of $status is 1.

Table 2. History Version |  Change  
---|---  
9.1.01 |  Characters that are not known in the target character set are not stripped from the string (in contrast to Uniface 8).  

**Related Information**  

[$stripattributes](stripattributes.md "Return the result of removing character attributes, frames, and rulers from String.")