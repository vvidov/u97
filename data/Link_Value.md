[📋 Table of Contents](../toc.md)

---

# Link Value

Target URL of the current link. 

## Description

Specify a value for this property when defining a hyperlink, either as a hyperlink HTML control (for text links), or as an image HTML control (if you want the image to be a link).

The value of this property is concatenated with the value of [Link Text](Link_Text.md "Visible text of the link.") for text hyperlinks or [Image Source](Image_Source.md "Path and file name of the image to display.") for image links, and Target Window, to provide the contents of the <A HREF> tag in the HTML layout. 

Uniface uses the = Proc statement to evaluate the contents of this field at run time. Therefore, you can use a field substitution to generate the desired URL. For example, you can enter %%LINKVALUE.MYENT.MYMODEL%%% to use the contents of the LINKVALUE field. 

## Applies To

  * [Hyperlink](Hyperlink_HTML_control.md "USP widget for a text hyperlink. \(To use an image as a hyperlink, use the Image USP widget.\)")

  * [Image](Image_HTML_control.md "USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.")