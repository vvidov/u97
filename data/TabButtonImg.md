[📋 Table of Contents](../toc.md)

---

# TabButtonImg

Specifies an image to be used for the tab button, if enabled.

Attribute |  Value  
---|---  
Physical Property Name|  TabButtonImg  
Property Type|  String  
Dynamic?|  Yes  
Default|  None  
Valid Value|  @ImageFile or ^Glyph  
  
## Description

If the TabButton property is True, a button is displayed on the active tab. By default, this button has a close symbol, but you can replace it with an image using the TabButtonImg property. 

## Using in Proc

You can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     putitem/id vProperties, "TabButton", "True"
    putitem/id vProperties, "TabButtonImg", "@CloseBtn.png"
    putitem/id vProperties, "TabButtonImgHover", "@CloseBtnHover.png"
    
    $fieldproperties(FLD) = vProperties

## Applies To

  * TabEx

**Related Information**  

TabButton

[TabButtonImgHover](TabButtonImgHover.md "Specifies an image to be used for the tab button, if enabled, when the mouse cursor hovers over the tab button.")