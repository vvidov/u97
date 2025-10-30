[📋 Table of Contents](../toc.md)

---

# Value and Representation for Pictures

Picture fields that have not been defined as data type Image or String require a ValRep list to load an image or glyph.

This is because Uniface needs to know how the data in the field should be interpreted. Also, string fields that do not contain an image specification (that is, the data in the field does not conform to the @FileName or ^GlyphName syntax) require a Value and Representation list for the same reason.

If you define a ValRep list for a picture field, enter the actual field data in the Value entry, and the image or glyph that you want to display for each value in the Representation entry (using the syntax @FileName for image files or ^GlyphName for glyphs ).

You can test for the Value of the picture field at run time using Proc code (but you cannot test for the Representation). You can also read and update the values and representations of picture fields at run time via Proc code instructions.

**Related Information**  

[Picture](Picture_1.md "The picture widget displays an image.")

[Picture](dsp_picture.md "The Picture DSP widget displays an image.")