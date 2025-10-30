[📋 Table of Contents](../toc.md)

---

# Target Window

Type of target window into which the linked page is loaded. 

## Description

Specify a value for this property when defining a hyperlink, either as a hyperlink HTML control (for text links), or as an image HTML control (if you want the image to be a link). The default types of target window are: 

  * Blank 

  * Parent 

  * Self 

  * Top 

The value of this field is conactenated with the values of [Link Text](Link_Text.md "Visible text of the link.") for hyperlink widgets or [Image Source](Image_Source.md "Path and file name of the image to display.") for image widgets, and [Link Value](Link_Value.md "Target URL of the current link.") to provide the content of the <A HREF> tag in the HTML layout. 

Uniface uses the = Proc statement to evaluate the contents of this field at run time. Therefore, you can use a field substitution to specify the desired target window. For example, you can enter %%TARGETWIN.MYENT.MYMODEL%%% to use the contents of the TARGETWIN field. 

## Applies To

  * [Hyperlink](Hyperlink_HTML_control.md "USP widget for a text hyperlink. \(To use an image as a hyperlink, use the Image USP widget.\)")

  * [Image](Image_HTML_control.md "USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.")