[📋 Table of Contents](../toc.md)

---

# Using Glyphs 

You can use glyphs as icons or pictures, in buttons, and as backrgound images.

  1. To use a glyph as an icon or a picture:

     1. Select a command button, panel button, or picture widget.

     2. Choose Go To ► Properties and set the Data Type to Image (glyph).

The Windows command button does not support images within the command button. If you want image functionality in command buttons, set Representation to Uniface.

     3. In the field's Initial Value property, specify the name of the glyph to appear on the button or field.

Uniface can automatically scale an image to fit a command button (use the Scale and Preserve Aspect properties). If you load a glyph for which there are a number of variations, Uniface attempts (automatically) to load the one with the most suitable size. Microsoft Windows metafiles are rendered on a bitmap correctly sized before displaying.

  2. To use the glyph as a background image:

     1. Select a form component an choose Go To ► Window Properties.

     2. In the Background Image property, select the glyph you want to use.

[Defining Glyphs](Define_a_glyph.md "When defining glyphs, you can select a primary and a secondary file.")