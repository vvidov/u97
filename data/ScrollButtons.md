[📋 Table of Contents](../toc.md)

---

# ScrollButtons

The ScrollButtons widget property defines images to use for the left and right scroll buttons. 

Attribute |  Value  
---|---  
Physical Property Name|  ScrollButtons  
Property Type|  String  
Dynamic?|  Yes  
Default|  Windows scroll buttons  
Valid Value|  Comma-separated list of two image or glyph names; for example: @LeftImageFile, @RightImageFile ^LeftGlyphName, ^RightGlyphName If only one image is specified, the property is ignored.  
  
## Description

This property only works for a single-line, horizontal tab strip . 

If two images are defined, they are positioned to the left and the right of the tab strip. The size is determined by the height of the tab strip. The width of the buttons are determined by the image width.

If no ScrollButtons are defined, default scroll buttons are displayed in the default Windows representation and location (both buttons appear in the right-hand corner of the scroll bar).

## Applies To

TabEx

**Related Information**  

[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.")