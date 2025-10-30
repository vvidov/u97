[📋 Table of Contents](../toc.md)

---

# Link Text

Visible text of the link. 

## Description

The value of this property is concatenated with the value of the Link Value and Target Window properties to provide the contents of the <A HREF> tag in the HTML layout. 

Uniface uses the = (assignment) Proc statement to evaluate the contents of this field at run time. Therefore, you can use a field substitution to generate the desired link text. For example, you can enter %%LINKTXT.MYENT.MYMODEL%%% to use the contents of the LINKTXT field. 

## Applies To

[Hyperlink](Hyperlink_HTML_control.md "USP widget for a text hyperlink. \(To use an image as a hyperlink, use the Image USP widget.\)")