[📋 Table of Contents](../toc.md)

---

# RawHTML

The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  RawHTML RawHtml_updatable  
Physical Widget Name |  plain(rawhtml=true;clientsyntaxcheck=false)[syntax=ned,npr] plain(rawhtml=true;clientsyntaxcheck=false)[syntax=npr]  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on clicking the text  
Extended Triggers |   
  
## Description

The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text. For example, product descriptions can be formatted into paragraphs, and use fonts and text styling codes. 

The RawHTML widget comes in two versions:

  * RawHTMLfield value cannot be modifed at runtime. The field syntax is set to NED, NPR (non-editable and no prompt) in usys.ini.

  * RawHTML_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). The field syntax is set only to NPR (no prompt)

## Widget Properties

The RawHtml widgets support the HTML attributes and CSS style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-decoration) property, the value blink is not supported.