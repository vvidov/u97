[📋 Table of Contents](../toc.md)

---

# Picture

The Picture DSP widget displays an image.

Attribute  |  Value  
---|---  
Logical Widget Name  |  Picture Picture_updatable  
Physical Widget Name |  image(clientsyntaxcheck=false)[syntax=ned,npr] image(clientsyntaxcheck=false)[syntax=npr]  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on double-click  
Extended Triggers |   
  
## Description

The value of the field can be an image in the database, on the file system, a URL, or a glyph. However, if the value of the field is to be set dynamically on the client using the JavaScript API, the Data Type must be Image (url).

The Picture widget comes in two versions:

  * Picturefield value cannot be modified at runtime. The field syntax is set to NED, NPR (non-editable and no prompt) in usys.ini.

  * Picture_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). The field syntax is set only to NPR (no prompt)

## Widget Properties

The Picture widgets support the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * It is not possible to set the html:src property for this widget. To change an image, you must change the field value.