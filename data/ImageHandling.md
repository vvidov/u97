[📋 Table of Contents](../toc.md)

---

# Image Handling

Uniface can display and print pictures that are stored as image files on disk, as glyphs, or BLOBs in a database. The type of picture can affect performance.

Table 1. Referencing Pictures Notation  |  Meaning  | Performance Impact  
---|---|---  
^Glyph |  Load the glyph named Glyph.  | Glyphs are compiled images and can provide significant performance gains. The location of glyphs depends on the configuration, but may be in a UAR film, UOBJ.TXT, or a DOL file.   
@FileName |  Load the image from the disk file FileName.  | Loading an image from disk is far more expensive in terms of I/O than loading the equivalent glyph. This is not an important consideration if you do not need to do this very often, or you do it only temporarily in the Development Environment.  
#FieldName |  Load the image from the BLOB field FieldName.  | Depending on your DBMS, loading a BLOB from the database is probably faster than loading a disk file.   
&URL | In server pages only, display the image specified by the URL. | In Web applications, this is the fastest way to load images. Uniface is not actually involved in displaying the image, and depending on the environment, images may be loaded from cache.  
  
Fields of any data type can be picture fields: 

  * Fields with data type Imageimages, glyphs, or BLOBs are loaded automatically

  * Fields with data type Stringimages and glyphs (but not BLOBs) are loaded automatically if the data uses the picture notation. If the string picture field does not conform to this syntax, a ValRep list must be defined.

  * Fields with other data typesrequire a ValRep list to load an image or glyph because Uniface needs to know how the data in the field should be interpreted. 

If no path is specified for an image file (@FileName), Uniface looks for the image in the current directory or in the directory specified by the Images assignment setting. If you use an explicit path to specify an image, this setting is ignored. 

**Subtopics**

  * Image Data Types  
When you define a field to store image data, there are a number of data types available. These data types are all variations of the Image data type.
  * Value and Representation for Pictures  
Picture fields that have not been defined as data type Image or String require a ValRep list to load an image or glyph.
  * Images as Initial Values in Control Fields  
An image can be loaded as an initial value in a control field such as a command button.
  * [How Images are Displayed](DISPLAYING_PICTURES_AT_RUN_TIME.md)  
When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.
  * Pasting and Importing Images at Run Time  
When pasting or importing data into a picture field at run time, Uniface decides the value to assign to the field based on the formats that the data source makes available and the field's data type.
  * Supported Image Formats  
Uniface provides a wide range of filters that transparently support many image formats. Loading an image that has been stored in a supported format causes it to appear, whatever the runtime graphical environment.
  * [Image Handling Errors](ERRORS_AND_IMAGE_HANDLING.md)  
If Uniface cannot display an image, it displays the fie specification or a GUI-specific error.
  * Specifying the Location of Image Files  
Images that are specified with the @ sign (for example, @donald.gif) are loaded from the file system. By default, Uniface tries to load image files from the working directory, but you can specify a different default directory.

**Related Information**  

[Glyphs](GLYPH_OVERVIEW.md "Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on.")