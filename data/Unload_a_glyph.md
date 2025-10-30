[📋 Table of Contents](../toc.md)

---

# Modifying Glyphs

You cannot modify a glyph directly in Uniface. You must first copy the image to a file and modify it using your prefered image editor, before replacing the glyph in Uniface. Instead of replacing the original glyph item, you can create a new variation (glyph item).

For example, you can create different language variations of the same glyph, or create both a color and monochrome version. 

  1. To copy a glyph to a file:

     1. Select a glyph and choose Edit ► Unload.

The glyph is copied to a bitmap file in the IDE's project directory (unless otherwise specified). If the glyph contains a secondary image, the image is unloaded as two filesthe primary image file with the .bmp file extension, and the secondary image file with the .amp file extension.

The original glyph remains unchanged in the Repository.

     2. Modify the image file using your prefered image editor.

  2. To replace a glyph, delete the original glyph object and create a new glyph object with the same name. 

  3. To create a new variation, select the original glyph object and create a new glyph item.