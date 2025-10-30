[📋 Table of Contents](../toc.md)

---

# Differences Between P_MSWINX and P_X11 Output

For enhanced printing, Uniface provides the P_MSWINX device translation table for Windows and the P_X11 table for PostScript. However, there are differences in print output produced, especially in the way colors and images are handled.

Functionality |  P_MSWINX |  P_X11  
---|---|---  
Color printing ![Note icon](../images/note_icon.gif)Note: Color printing is only possible if Print using colors is selected in the Print Job Model. |  Only index colors can be printed. |  Index colors can be printed. Web colors (which are set using the Background and Foreground widget properties) can be printed.  ![Note icon](../images/note_icon.gif)Note: It is not possible to combine index colors and web colors in a single component.  
Color code 0 in labels |  Transparent background ![Graphical content.](../images/labelColorWin.jpg) |  Background is Uniface color 0 ![Graphical content.](../images/labelColorPS.jpg)  
Labels |  Labels can be printed in bold, italic or with underline.  |  Labels cannot be printed in bold, italic or with underline. Text is printed in the normal font.  
Underscores indicating shortcuts  In a label, a character that is preceded by a % sign, is rendered onscreen as an underscore. |  Label is printed without an underscore ![Graphical content.](../images/labelUnderscoreWin.jpg) |  Label is printed with a literal % sign. ![Graphical content.](../images/colorPrintPS.jpg)  
Text wrapping in buttons ![Graphical content.](../images/buttonTextWrapping.jpg) |  Text that does not fit the button is wrapped.  ![Graphical content.](../images/buttonTextWrappingWin.jpg) |  Text that does not fit the button is clipped. ![Graphical content.](../images/buttonTextWrappingPS.jpg)  
Image aspect ratio |  The image is clipped to the field borders, ignoring the Preserve Aspect property.  ![Graphical content.](../images/imageAspectWin.jpg) |  The image fits the field width, and the image aspect ratio is maintained. ![Graphical content.](../images/imageAspectPS.jpg)  
Images scaling in percentage |  Not supported |  Not supported  
Transparent images ![Graphical content.](../images/imageTransparent.jpg) |  Background is black ![Graphical content.](../images/imageTransparentWin.jpg) |  Background is transparent ![Graphical content.](../images/imageTransparentPS.jpg)  

**Related Information**  

Device Translation Tables for Printing

[Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")

Image Handling