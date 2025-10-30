[📋 Table of Contents](../toc.md)

---

# Label

A label object displays text on a component.

Characteristic |  Description  
---|---  
Logical Widget Name: |  Label   
Physical Widget Default Definition:  |  ulabel  
Standard Triggers: |  Labels do not have triggers.  
Extended Triggers: |  None  
  
## Description

Labels are treated as widgets because they physically represent a development object on a component, just as widgets represent fields. However, you cannot give them logical names and their properties are not dynamic. Only the Label Text property can be set in Proc (using $labelproperties). 

Label properties can be set using the pop-up menu on a label in the layout editor. The default values for Transparency and Default Font properties can be set in the application's .ini file. Use the following line in your .ini file to control transparency and font for all labels:

     .L=ulabel(transparency=on;labelfont=label)

If transparency is not specified, the default is Off. 

If a label is not completely filled and its background color matches that of the component, Uniface reduces the label to fit the text, exposing any borders otherwise covered by the field. Uniface does not shrink labels that do not meet these criteria, so borders could be obscured, even though the contents of the fields fit within the borders. 

In character mode, labels are not supported but are mapped to background text. 

## Label Properties

  * Horizontal Alignment
  * Vertical Alignment
  * Transparency
  * Label Font
  * Repetition
  * Label Text
  * Color
  * [Inherit Colors](InheritColors.md "Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.") (.ini file only)
  * Anchor(.ini file only)

**Related Information**  

[Labels](LABELS.md "Labels are development objects that contain text that appears on a presentation component.")

[$labelproperties](labelproperties.md "Get and set the text of an attached label.")