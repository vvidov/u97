[📋 Table of Contents](../toc.md)

---

# Background Image

Image used as background for the application window, form, entity, or area frame. 

"backimage=@FileName | ^GlyphName"

## Usage

Dynamic? |  Yes for entities, forms, and startup shells No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  See Image Properties  
  
##  Forms, Entities, and Startup Shells

The specified image can be a glyph, an image file on the file system, or an image stored in the database. In the Development Environment, set the Image Type property. For more information, see Image Type. In Proc, prefix the specified name with the symbol for its type. 

The Background Image property is dynamic and can be specified in Proc as BackImage using the following Proc instructions: 

  * [$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")sets the background image for the form.

  * [$applproperties](applproperties.md "Set the representation properties of the startup shell.")sets the background image for the startup shell

  * [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")sets the background image for an entity.

You can also specify a default background image using the following settings in the .ini file.

  * DefEntityfor the default entity widget
  * Shellfor startup shells, and forms
  * Windowfor form components

Although it is possible to specify an absolute path to an image, it is preferable to specify a relative path using the initialization setting Images. 

![Note icon](../images/note_icon.gif)Note: The BackImage property replaces the image window property, which was not dynamic. Existing forms that have the image property set continue to work, but if the BackImage property is set, it takes precedence over image.

## Area Frames

You can specify the background image for area frames using entries in the [areaframes] section of the .ini. it is not possible to fo this in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

## Combining Background Image and Color

If both a background image and a background color are specified, the background image may obscure the background color. Since it possible to specify these properties in several places, you may get unexpected results. For example, if a default background image is specified for form windows in the .ini file:

     [APPLICATION]
    window=uwindow(backimage=^I_OK)

and the Background Color (BackColor) is set in Proc: 

     $windowproperties()="backcolor=blue"

the complete property setting becomes:

     backimage=^I_OK;backcolor=blue

In this case, the background color will not be visible.

## Image Properties

The following properties can be applied to the image specified by Background Image.

  * Horizontal Alignment
  * Vertical Alignment
  * Horizontal Scaling
  * Vertical Scaling
  * Preserve Aspect Ratio

## Applies To

  * Entities
  * Forms
  * Startup Shells
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")