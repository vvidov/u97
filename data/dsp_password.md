[📋 Table of Contents](../toc.md)

---

# Password

The Password DSP widget masks the value of the field so that the value is not readable.

Attribute  |  Value  
---|---  
Logical Widget Name  |  Password  
Physical Widget Name |  htmlinput(html:type=password)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on double-click  
Extended Triggers |  OnBlur OnChange OnSyntaxError OnSyntaxErrorResolved  
  
## Widget Properties

The default Password widget supports the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-align) property, the value justify is not supported.

  * For the Text Alignment (style:text-decoration) property, the value blink is not supported.

  * If the HTML element in the layout has the attribute type="text", the text in the field will not masked. 

![Note icon](../images/note_icon.gif)Note: Prior to Uniface 9.7, this widget was implemented as a JavaScript control and the HTML element in the layout had the attribute type="text". If your are using the newer HTML5 implementations of this widget, and your DSP was created prior to Uniface 9.7, you need to remove this attribute from the layout.