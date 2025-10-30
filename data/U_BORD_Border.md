[📋 Table of Contents](../toc.md)

---

# Border

Display a border around the entity or occurrence.

Attribute |  Value  
---|---  
Physical Property Name| U_BORD  
Property Type| choice  
  
Value  |  Description  |  Example  
---|---|---  
No  |  No border is displayed (default) |  ![No border around the entity](../images/BorderNo.png)  
Yes |  Displays a visible border around each entity, with a reserved space of one character cell inside the border. If the object has a background color, this color is not applied to the inside reserved space.  |  ![Border around the entity](../images/Border.png)  
Occurrence |  Displays a visible border and a space between each occurrence. If the object has a background color, this color is not applied to the inside reserved space. |  ![Entity occurrences with border](../images/BorderOcc.png)  
  
## Description

To set the Border property, right-click in the entity or the area frame in the component layout and choose Border ► Yes. 

If the entity is attached and the form resized, this has no effect on the border. 

If both Border and BorderType are defined, two borders are displayed.

![Note icon](../images/note_icon.gif)Note: Consider using the BorderType property rather than Border. It provides more flexibility for entity borders. It matches the borders of the entity as drawn in the layout, is completely filled if a background color is defined, and is resized if the entity is resized. It also allows a flat border that can have a color. 

## Compatibility 

If both the Border and BorderType properties are set, two borders are displayed. 

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")

**Related Information**  

[BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")