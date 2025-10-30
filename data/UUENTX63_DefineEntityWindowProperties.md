[📋 Table of Contents](../toc.md)

---

# Define Entity Window Properties

Define the properties of the current entity on Windows platforms.

You can define colors and a background image to use for this entity when it is displayed. The values provided here override any values set in the application .ini file. In turn, they can be overridden at runtime by the $entityproperties and $curEntProperties Proc functions.

![Note icon](../images/note_icon.gif)Note: For properties not visible in this form, click More and set them in the More Properties form.

## Fields

Table 1. Entity Widget Properties Physical Property Name |  Property  
---|---  
Attach |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")  
AttachMargin |  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.")  
BorderType |  [BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")  
BorderRadius |  [BorderRadius](BorderRadius.md "The BorderRadius property causes the border of the area frame or entity to have rounded corners. The degree of rounding is determined by the value of the property.")  
**Color Properties** |    
BackColor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
ForeColor |  [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")  
BorderColor |  [BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.")  
BackColorFill |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
BackcolorStart |  [BackColorStart](BackColorStart.md "The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.")  
GradientStart |  [GradientStart](GradientStart.md "The GradientStart property defines the edge of the area frame or entity from which to start shading the gradient background color. The shading ends at the opposite side.")  
DropShadowColor |  [DropShadowColor](DropShadowColor.md "The DropShadowColor property causes the area frame or entity to be displayed with a 4-pixel shadow of the specified color to the right and bottom of the object.")  
**Background Image Properties** |    
BackImage |  [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")  
HAlign |  [Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.")  
VAlign |  Vertical Alignment  
Hscale |  [Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.")  
VScale |  Vertical Scaling  
PreserveAspect |  [Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times")  
  
**Related Information**  

[Controlling the Appearance of an Application](ApplicationAppearance.md "For most users, the user experience is dominated by the user interface and the ease with which they can accomplish their tasks. The application appearance includes the colors, images, widgets, and fonts. The ease of use is determined by the application design as a whole, the controls, navigation, menus, toolbars, and messages, and the sequencing of forms and events.")

[Presentation Properties](representationProperties.md "Presentation properties affect the visual representation of the application and data. Each object that can be viewed in the user interface has a collection of presentation properties that can be used to control what it looks like, and some other aspects of its visual behavior. They include widget properties of fields, entities and occurrences \(where applicable\), window properties of form and startup shells, HTML style properties in web applications, as well as custom properties.")

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")