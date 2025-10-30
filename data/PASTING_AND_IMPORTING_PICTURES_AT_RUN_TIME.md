[📋 Table of Contents](../toc.md)

---

# Pasting and Importing Images at Run Time

When pasting or importing data into a picture field at run time, Uniface decides the value to assign to the field based on the formats that the data source makes available and the field's data type.

Table 1. Pasting and importing pictures at run time Data type  |  Accepted formats in order of preference   
---|---  
Image |  Glyph name, file name, metafile, bitmap, url   
Image@  |  File name   
Image^  |  Glyph name   
Image#  |  Metafile, bitmap   
Image& | URL  
Raw  |  Metafile, bitmap, glyph name, file name   
String  |  Glyph name, file name   
Other  |  None   
  
Pasting from the clipboard may provide a bitmap or a metafile if an image was cut or copied from a non-Uniface application. If an image was cut or copied from a Uniface application, the file name or glyph name are also available on the clipboard.

![Note icon](../images/note_icon.gif)Note: You cannot paste or import into a picture field if a ValRep list has been defined for it, regardless of its data type.

**Related Information**  

[How Images are Displayed](DISPLAYING_PICTURES_AT_RUN_TIME.md "When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.")

[Image Handling Errors](ERRORS_AND_IMAGE_HANDLING.md "If Uniface cannot display an image, it displays the fie specification or a GUI-specific error.")