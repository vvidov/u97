[📋 Table of Contents](../toc.md)

---

# Picture

USP widget that displays an image located in a directory defined at runtime, based on assignment settings.

Characteristic |  Description  
---|---  
Name:|  picture  
XHTML placeholder:|  <x-subst type="value"> For more information, see <x-subst type="WidgetType">.  
  
## HTML Control Properties

  * [Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.")do not load the field into the server page if it does not need to be sent to the browser.

## Description

It is not possible to specify a source image for this control. Instead, the location of the source image is determined at run time, using the assignment file settings for the Uniface Server. The name of the source image is then included in the <img> tag in the HTML source file. If you want to use a specific image or use an image as a hyperlink, you must use the image HTML control. 

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst type="value" name="PIC.MY_ENTITY.MY_MODEL">
      <img src="" name="PIC.MY_ENTITY.MY_MODEL">
    </x-subst>

**Related Information**  

[Image](Image_HTML_control.md "USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.")