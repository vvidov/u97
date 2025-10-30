[📋 Table of Contents](../toc.md)

---

# PictureButton

The PictureButton DSP widget represents a field as a clickable image. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  PictureButton PictureButton_updatable  
Physical Widget Name |  image(clientsyntaxcheck=false)[syntax=ned] image(clientsyntaxcheck=false)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")  
Extended Triggers |   
  
The PictureButton comes in two versions:

  * PictureButtonfield value cannot be modifed at runtime. The field syntax is set to NED (non-editable) in usys.ini.

  * PictureButton_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). 

## Widget Properties

The Picture Button widgets support the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * It is not possible to set the html:src property for this widget. To change an image, you must change the field value.