[📋 Table of Contents](../toc.md)

---

# EditBox

The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.

Attribute  |  Value  
---|---  
Logical Widget Name  |  EditBox  
Physical Widget Name |  htmlinput(html:type=text;detail=dblclick)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on double-click  
Extended Triggers |  OnBlur OnChange OnSyntaxError OnSyntaxErrorResolved  
  
## Description

The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data. It supports proportional fonts and can handle all Uniface data types except Image. 

Uniface defines all component fields to which no dynamic widget type is attributed as edit boxes, whether they exist in the database or not. Similarly, if the widget for any component field is unavailable at runtime, for whatever reason, Uniface treats that field as an edit box.

If you need to represent multiple lines of text, use the TextArea widget for plain text or the RawHTML widget for HTML-encoded text.

## Widget Properties

The EditBox widget supports the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-align) property, the value justify is not supported.

  * For the Text Alignment (style:text-decoration) property, the value blink is not supported.