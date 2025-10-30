[📋 Table of Contents](../toc.md)

---

# Glyphs

Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on. 

The glyph format is similar to a Microsoft Windows bitmap file (.bmp), but is OS-independent and DBMS-independent because it is stored in the Repository. The format of the source image is not important, except that the format should be one supported by Uniface. Uniface contains a large range of image filters, which enable you to load image files irrespective of their format. 

Each glyph definition must contain at least one glyph item, although it can contain more. Glyph items enable you to create variants of the same image for different environments. At run time Uniface displays the variant that is appropriate to the environment, for example, a 16-bit color glyph instead of a 32-bit color glyph. 

**Subtopics**

  * [Defining Glyphs](Define_a_glyph.md)  
When defining glyphs, you can select a primary and a secondary file.
  * Modifying Glyphs  
You cannot modify a glyph directly in Uniface. You must first copy the image to a file and modify it using your prefered image editor, before replacing the glyph in Uniface. Instead of replacing the original glyph item, you can create a new variation (glyph item).
  * Using Glyphs  
You can use glyphs as icons or pictures, in buttons, and as backrgound images.

**Related Information**  

Image Handling

[How Images are Displayed](DISPLAYING_PICTURES_AT_RUN_TIME.md "When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.")

[Uniface Glyphs](Glyphs.md "Uniface delivers an extensive set of glyphs for use in its own tools and editors. New glyphs are added in each new version of Uniface, sometimes replacing older glyphs, sometimes as additions.")