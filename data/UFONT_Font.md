[📋 Table of Contents](../toc.md)

---

# Label Font

Font to use for the label 

Attribute |  Value  
---|---  
Physical Property Name| UFONT  
Property Type| single-line string  
  
## Description

Select (default) to use the font definition in the application's .ini file.

The specified label font is also used in tool tip text for widgets that support tool tips.

This property can be set only via the pop-up menu on a label. You can set the default font in the the application's .ini file.

By default, the label rectangle includes a 2 pixel margin around the text, which can cause the label to wrap, even if there appears to be enough space for the text. To prevent this from happening:

  1. Set Label Font to FormText. This makes the label rectangle behave as if it has no margin, preventing unnecessary wrapping.

  2. Ensure that the FormText font defined in usys.ini is the same as font0.
         
         ;usys.ini
         [screen]
         font0=Arial,Western,8,regular
         FormText=Arial,Western,8,regular

## Applies To

[Label](Label.md "A label object displays text on a component.")

**Related Information**  

[Labels](LABELS.md "Labels are development objects that contain text that appears on a presentation component.")