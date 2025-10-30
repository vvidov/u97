[📋 Table of Contents](../toc.md)

---

# Tab Strip Image

The Tab Strip Image widget property specifies an image that can be used as a background for the complete horizontal tab strip. 

Attribute |  Value  
---|---  
Physical Property Name|  TabStripImage  
Property Type|  string  
Dynamic?|  Yes  
Default|  None  
Valid Value|  @ImageFile or ^GlyphName  
  
## Description

This property only works for single line, horizontal tab strips, and when a Default Image is defined. When an image is defined for Tab Strip Image, it is automatically expanded to fit the complete width of the tab widget. 

You can set the Tab Strip Image property to ensure a consistent background for the whole strip when Default Image is a transparent image, or when tabs are transparent images and the selected one has a color. 

## Example: Effect of Tab Strip Image

If no image is defined for Tab Strip Image, the background of the tab strip (in the red block) follows the Windows theme: 

Figure 1. No Tab Strip Image  
![No Tab Strip Image](../images/tabstripimage_no.png)

In the following illustration, the same image is defined for both the Default Image and the Tab Strip Image.

Figure 2. Tab Strip Image Defined  
![Tab Strip Image Defined](../images/tabstripimage.png)

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

**Related Information**  

[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.")