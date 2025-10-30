[📋 Table of Contents](../toc.md)

---

# FlatButton

The FlatButton DSP widget represents a field as hyperlink. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  FlatButton FlatButton_updatable  
Physical Widget Name |  plain(rawhtml=false;clientsyntaxcheck=false)[syntax=ned] plain(rawhtml=false;clientsyntaxcheck=false)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on click  
Extended Triggers |   
  
## Description

The value of a FlatButton is represented as blue underlined text, the conventional formatting for a link. When the cursor is positioned over the field, it becomes a pointing hand. 

The FlatButton comes in two versions:

  * FlatButtonfield value cannot be modifed at runtime. The field syntax is set to NED (non-editable) in usys.ini.

  * FlatButton_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). 

## Widget Properties

The FlatButton widgets support HTML attributes and style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * It is not possible to set the html:href property for this widget.