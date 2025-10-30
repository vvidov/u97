[📋 Table of Contents](../toc.md)

---

# DefEntity

Sets the widget properties of the default entity widget in Form and Report components. Windows only.

DefEntity=udefentity(Properties)

Example: defentity=udefentity(bordertype=flat; bordercolor=blue)

## Arguments

Propertiessemi-colon delimited list of property-value pairs. 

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
  
Default value:  |  None  
---|---  
File section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.") and/or [[entities]](_entities__009CB4B5DE7A47129E50771977D9403A.html "The \[entities\] section is used to set widget properties for the default entity widget used to represent entities in form components on Windows. It is possible to set the widget properties for the widget, for specific entities, for all entities with the same name, or for an entity in a specific form component.") ![Note icon](../images/note_icon.gif)Note: When defined in both locations, the definition in the [entities] is used.  
  
## Description

The default entity widget is used when the Widget Type property of the entity is set to none and the component runs on Windows. 

You can use the DefEntity setting to define the default appearance of all entities in the application. You can override these defaults for specific entities in the Development Environment when editing widget properties for the entity.

You can change the runtime values of entity widget properties using the $entityproperties and $CurEntProperties Proc functions.

## Example: Setting DefEntity

     [application]
    defentity=udefentity(backcolor=#deefff;backimage=^blue_banner;valign=top;halign=left;hscale=100 ;vscale=20)

**Related Information**  

[Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")

Entity Widget Properties

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")