[📋 Table of Contents](../toc.md)

---

# Image Handling Errors

If Uniface cannot display an image, it displays the fie specification or a GUI-specific error.

Uniface displays the file specification instead of the image if:

  * The field is not data type Image and is not a picture widget.

  * Your operating environment is not compatible with the type of image loaded (for example, you are working in character mode).

Uniface displays a GUI-specific error if:

  * Uniface cannot find the file.

  * Uniface cannot open the file for some reason.

  * The image format is not supported by Uniface.

**Related Information**  

[How Images are Displayed](DISPLAYING_PICTURES_AT_RUN_TIME.md "When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.")