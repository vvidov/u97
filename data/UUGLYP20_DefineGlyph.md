[📋 Table of Contents](../toc.md)

---

# Define Glyph

Load a new glyph or view the properties and image of existing glyphs.

You can use a glyph as an icon, a background for a component, or as image data in the application. 

## Menu Options

Use the following menu options to define and manage glyphs: 

  * File ► Update UOBJdelete compiled object in UOBJ 

  * Edit ► New Glyphcreate new instance of glyph 

  * Edit ► Duplicate Glyphsave current glyph under a different name 

  * Edit ► Delete Glyphdelete current instance of glyph 

  * Edit ► Compilecompile the current glyph 

  * Edit ► Unloadunload a glyph to file. Note: You cannot use this form to change the properties of an existing glyph. 

## Fields

  * Glyph [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Language](globObjLanguage.md "Language code for the global object with which you are working.")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

The following properties are derived from the original image and cannot be changed. 

  * Heightheight of the glyph in pixels; read-only. 

  * Widthwidth of the glyph in pixels; read-only.

  * Colorsnumber of colors used in the image; read-only 

Glyphs are only supported for Windows platforms, so the properties GUI, GUI-Specific, and Full-Color cannot be modified:

## How to

  * [Defining Glyphs](Define_a_glyph.md "When defining glyphs, you can select a primary and a secondary file.")

**Related Information**  

[Glyphs](GLYPH_OVERVIEW.md "Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on.")