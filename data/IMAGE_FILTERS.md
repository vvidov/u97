[📋 Table of Contents](../toc.md)

---

# Supported Image Formats

Uniface provides a wide range of filters that transparently support many image formats. Loading an image that has been stored in a supported format causes it to appear, whatever the runtime graphical environment.

The image filters only work with bitmap-oriented image formats. Vector-oriented mark-up languages such as PostScript and HP-GL are not supported. 

The image filters recognize the format of the image to be loaded from the file extension, or, if that is not available, the header information of the image data. Images that are encoded with the CMYK color model (as opposed to RGB) are not supported.

The image filters in Uniface only work in one direction. They can load any of the supported image formats and convert it to a proprietary format that can be displayed on all platforms. They cannot convert one format to another, or export from the Uniface format to another format.

Table 1. Supported Image Formats Format  |  Description   
---|---  
BAF  |  Microsoft Windows or OS/2 Array file   
BMP  |  Microsoft Windows or OS/2 Bitmap file   
DIB  |  Microsoft Windows or OS/2 Dibmap file   
GEM  |  Digital Research (Novell)   
GIF  |  CompuServe Inc.   
ICO  |  Microsoft Windows or OS/2 Icon   
IFF  |  Electronic Arts (IFF/LBM)   
JPG  |  JPEG format  
MAC  |  Macintosh MacPaint Monochrome   
PBM  |  Poskanzer Portable   
PCX  |  Zsoft   
PIC  |  Pictor/PcPaint   
PICT  |  QuickDraw Pict (Macintosh)   
PNG  |  Portable Network Graphic (with some restrictions). The following features are not supported: 

  * Gamma corrections
  * Textual support
  * Ancillary chunks
  * Transparency in the Tree widget
  * Dimming on disabled controls and widgets

SGI  |  Silicon Graphics   
SUN  |  Sun Raster   
TGA  |  Truevision Targa   
TIF  |  Aldus/Microsoft Tiff   
UNI  |  Uniface internal storage format (used with glyphs)   
XBM  |  X-Windows Bitmap (monochrome)   
XPM  |  X-Windows Picture Bitmap (color)   
XWD  |  X-Windows Dump   
  
![Tip icon](../images/tip_icon.jpg)Tip: Cloud-based or remote desktop environments may have problems with displaying high-quality PNG images (32 bit). Consider using True Color or 24 bit colors to ensure that PNG images can be correctly displayed in all environments. 

**Related Information**  

[How Images are Displayed](DISPLAYING_PICTURES_AT_RUN_TIME.md "When Uniface displays pictures at runtime, it first displays an empty picture with the same color as the background of the parent area. Color bitmaps are matched as closely as possible on the display hardware.")

[Image Handling Errors](ERRORS_AND_IMAGE_HANDLING.md "If Uniface cannot display an image, it displays the fie specification or a GUI-specific error.")