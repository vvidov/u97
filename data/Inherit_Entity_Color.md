[📋 Table of Contents](../toc.md)

---

# EntColor

Determines whether the edit box inherits the color of the entity.

Attribute |  Value  
---|---  
Physical Property Name| EntColor  
Property Type| uboolean  
Dynamic?| Yes  
Default value| False  
  
## Applies to

[Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

## Description

![Note icon](../images/note_icon.gif)Note: The Inherit Colors property is available for more widgets than EntColor and always defaults to the Windows system color. However, for compatibility reasons, when EntColor=True, it takes precedence over the Inherit Colors property. This can result in inconsistent appearance. We therefore recommend that you use Inherit Colors rather than EntColor. 

When EntColor is true: 

  1. The edit box inherits the color of the entity. 

  2. If no color is defined for the entity, the color is inherited from the parent frame or a form. 

  3. If no color is defined for the parent, the visible color of the parent is used, _not_ the Windows default color for edit boxes. This is in contrast to the behavior of Inherit Colors property.

For more information, see [Color Inheritance](colorInheritance.md "It is possible to explicitly define background and foreground colors for most objects. If you do not explicitly define a color, the actual color used depends on the type of object, and on the Inherit Colors and Transparency properties \(where applicable\).").

**Related Information**  

Color

[Color Inheritance](colorInheritance.md "It is possible to explicitly define background and foreground colors for most objects. If you do not explicitly define a color, the actual color used depends on the type of object, and on the Inherit Colors and Transparency properties \(where applicable\).")

[Inherit Colors](InheritColors.md "Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.")