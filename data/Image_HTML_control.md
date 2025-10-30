[📋 Table of Contents](../toc.md)

---

# Image

USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.

Characteristic |  Description  
---|---  
Name:|  Image  
XHTML placeholder:|  <x-subst type="image"> For more information, see <x-subst type="WidgetType">.  
  
## USP Widget Properties

Table 1. Properties of Image USP Widget Property | Description  
---|---  
Image Source | Path and file name of the image to display.   
Link Value | Target URL for a link.   
Target Window | Type of target window into which the linked page is loaded.   
Shadow Image | Path and file name of a low-resolution image to display in the server page while the main image is loading.   
[Alternative Text](Alternative_Text.md "Text that is displayed if the Web Application Server cannot load the image. Typically it labels or describes the image.") | Text that is displayed if the image cannot be loaded.  
[Alignment](Alignment.md "Specify how the image is aligned within the field.") | Determines how the image is aligned in the field.   
[Border](Border.md "Width, in pixels, of the border that surrounds the image.") | Width, in pixels, of the border that surrounds the image.   
[Horizontal Spaces](Horizontal_Spaces.md "Number of pixels of white space to be inserted to the left and right of the image.") | Number of pixels of white space to be inserted to the left and right of the image.   
Vertical Spaces | Number of pixels of white space to be inserted above and below the image.   
Width | Width, in pixels or percentage, that overrides the original width of the image, causing the image to be scaled to the new width.  
[Depth](Depth.md "Height of the displayed image.") | Height, in pixels or percentage, that overrides the original height of the image, causing the image to be scaled to the new height.  
Exclude | Do not load the field into the server page; use only if the field does not need to be sent to the browser.  
  
## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst name="IMAGE.MY_ENTITY.MY_MODEL" type="image">
     <a href="" target="_blank">
        <img name="IMAGE.MY_ENTITY.MY_MODEL"
        src="file:///D:/Uniface9-02/project/p1.jpg" lowsrc=""
        alt="" border="" height="" hspace="" vspace="" width="">
     </a>
    </x-subst>

**Related Information**  

Picture