[📋 Table of Contents](../toc.md)

---

# Area Frames

Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component. 

Area frames have the following characteristics:

  * They can be drawn almost anywhere on the form or report, including on top of or behind another object. If you draw an area frame on top of another object, Uniface places it behind the object. 

  * They cannot overlap the outer edges of the header, trailer, or a break frame. 

  * When drawn inside a repeating occurrence, an area frame must be drawn with every repetition. Otherwise, it appears only inside the first occurrence of the entity. 

  * To be visible, visualization properties such as BorderType or BackColor must be set in the initialization file. These can set for the default area frame as well as for other named area frames.

Alternatively, you can set the Border and Color properties in the Development Environment using the context menu in the component layout. However, these properties are not very flexible and their use can interfere with other properties. 

  * The default name for area frames is FRAME, but you can define other frame names. Frame names are used in the .ini file to identify frames and apply properties. 

  * For printing purposes, an area frame that encloses an entity and is given the same name as the entity is treated as logical unit. For more information, see Named Area Frames.

## Area Frame Properties

The properties of area frames are static and cannot be changed at runtime. They are ignored when the component is printed.

To define properties for a named area frame, add an entry to the [areaframes] section of the application .ini file (be default usys.ini). Frames that do not have a name get the default name of FRAME. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

Table 1. Area Frame Properties  Physical Property Name  |  Property   
---|---  
Attach |  Attach to Window Border  
BorderType |  BorderType  
BorderRadius |  BorderRadius  
**Color Properties** |    
BackColor |  Background Color  
ForeColor |  Foreground Color  
BorderColor |  BorderColor  
BackColorFill |  Gradient Fill Style  
BackcolorStart |  BackColorStart  
GradientStart |  GradientStart  
DropShadowColor |  DropShadowColor  
**Background Image Properties** |    
BackImage |  Background Image  
Halign |  Horizontal Alignment  
Valign |  Vertical Alignment  
Hscale |  Horizontal Scaling  
Vscale |  Vertical Scaling  
PreserveAspect |  Preserve Aspect Ratio  
  
## Compatibility

Compatibility issues can arise when setting the Border and or Color in combination with area frame properties that can be set in the initialization file.

  * If both the Border and BorderType properties are set, two borders are displayed. 

  * If the Color is set for an area frame or entity, it overrides _all_ properties set in the initialization file, including BorderType and colors. 

To prevent these issues in existing components, it is recommended that you use the new properties only for new and modified components, and for new named area frames. 

When modifying a component to use the new properties for an entity or area frame, it is recommended that you set Color to No and turn Border off. For an entity, remove all entity property values set in the Entity Properties dialog. 

For more information, see Border and Color.

## Line Frames

Line frames are graphical elements used to define horizontal and vertical lines on form and report components. They have no properties. It is not possible to style them, or attach them to enable resizing.

**Subtopics**

  * Named Area Frames  
A named area frame can be used to define a logical unit that can be formatted in forms or used in reports to add and protect text as part of an entity. 

**Related Information**  

Headers, Trailers, and Break Frames

Named Area Frames