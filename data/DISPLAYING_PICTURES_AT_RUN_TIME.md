[📋 Table of Contents](../toc.md)

---

# How Images are Displayed

When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.

If the picture contains a monochrome bitmap, Uniface displays the foreground and background pixels on based on your definition of the Monochrome widget property.

Uniface displays a bitmap with a transparency mask ("icon") by displaying the transparent parts in the background color; the actual image is displayed as a monochrome or color bitmap as appropriate.

If the picture displays a metafile, Uniface first fills the picture field with the background color and then redraws the metafile on top of the background color. Metafiles are not rendered on a bitmap first.

A picture field does not indicate that it has focus. To indicate focus for a picture field, associate a label with the field. The label denotes the focus. A picture field does not dim the contents of the field if you disable the field with the DIM syntax definition.

**Related Information**  

Pasting and Importing Images at Run Time

Image Handling Errors