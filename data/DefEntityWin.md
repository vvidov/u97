[📋 Table of Contents](../toc.md)

---

# Default Entity Widget

In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list (with a minimum of one occurrence) as the default entity-level widget. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  udefentity  
Physical Widget Default Definition:  |  DefEntity initialization setting  
Standard Triggers: |  None  
Extended Triggers: |  None  
  
## Description

The default entity widget supports all entity- and field-level widgets, Unifields, labels, area frames, and lines. In the component layout, these elements can be arranged in any way that fits within the boundaries of the first entity occurrence. 

## Widget Properties

To set the widget's default properties, use the DefEntity initialization setting. These properties can be overridden for specific entities in the [entities] section of the initialization file. 

Any definitions in the initialization file are overridden by setting properties declaratively in the Uniface Development Environment. Click the `[>>]` button beside the Widget Type field to display the Define Entity Window Properties dialog box. Change the values and click OK. 

![Note icon](../images/note_icon.gif)Note: For properties that control the border appearance and gradient background color, click More and set them in the More Properties dialog. 

To set the property values at runtime, use the Proc commands $EntityProperties and $CurEntProperties. 

Table 1. Entity Widget Properties Physical Property Name |  Property  
---|---  
Attach |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")  
AttachMargin |  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.")  
BorderType |  [BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")  
BorderRadius |  [BorderRadius](BorderRadius.md "The BorderRadius property causes the border of the area frame or entity to have rounded corners. The degree of rounding is determined by the value of the property.")  
**Color Properties** |    
BackColor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
ForeColor |  Foreground Color  
BorderColor |  [BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.")  
BackColorFill |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
BackcolorStart |  [BackColorStart](BackColorStart.md "The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.")  
GradientStart |  GradientStart  
DropShadowColor |  DropShadowColor  
**Background Image Properties** |    
BackImage |  [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")  
HAlign |  Horizontal Alignment  
VAlign |  Vertical Alignment  
Hscale |  Horizontal Scaling  
VScale |  Vertical Scaling  
PreserveAspect |  Preserve Aspect Ratio  
  
## Compatibility

Compatibility issues can arise when setting the Border and or Color in combination with the entity frame properties that can be set in the initialization file.

  * If both the Border and BorderType properties are set, two borders are displayed. 

  * If the Color is set for an area frame or entity, it overrides _all_ properties set in the initialization file, including BorderType and colors. 

To prevent these issues in existing components, it is recommended that you use the new properties only for new and modified components, and for new named area frames. 

When modifying a component to use the new properties for an entity or area frame, it is recommended that you set Color to No and turn Border off. For an entity, remove all entity property values set in the Entity Properties dialog. 

For more information, see Border and Color.

## Applies To

Entities

**Proc**  

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$columnsyntax](columnsyntax.md "Set or return the syntax attributes for the field displayed in a column of a grid or multi-occurrence list.")

**Related Information**  

Entity Widget Properties

DefEntity

[[entities]](_entities__009CB4B5DE7A47129E50771977D9403A.html "The \[entities\] section is used to set widget properties for the default entity widget used to represent entities in form components on Windows. It is possible to set the widget properties for the widget, for specific entities, for all entities with the same name, or for an entity in a specific form component.")