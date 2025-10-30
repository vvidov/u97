[📋 Table of Contents](../toc.md)

---

# TabButtonImgHover

Specifies an image to be used for the tab button, if enabled, when the mouse cursor hovers over the tab button.

Attribute |  Value  
---|---  
Physical Property Name|  TabButtonImgHover  
Property Type|  String  
Dynamic?|  Yes  
Default|  None  
Valid Value|  @ImageFile or ^Glyph  
  
## Description

Use the TabButtonImgHover property to specify an image that is displayed when the mouse cursor hovers over the tab button. This property only works when a TabButtonImage is defined.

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

TabButtonImg