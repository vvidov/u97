[📋 Table of Contents](../toc.md)

---

# StaticText

The StaticText DSP widget represents a field as non-editable text.

Attribute  |  Value  
---|---  
Logical Widget Name  |  StaticText StaticText_updatable  
Physical Widget Name |  plain(rawhtml=false;clientsyntaxcheck=false)[syntax=ned,npr] plain(rawhtml=false;clientsyntaxcheck=false)[syntax=npr]  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")  
Extended Triggers |   
  
## Description

The StaticText widget comes in two versions:

  * StaticTextfield value cannot be modified at runtime. The field syntax is set to NED, NPR (non-editable and no prompt) in usys.ini.

  * StaticText_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). The field syntax is set only to NPR (no prompt)

## Widget Properties

The StaticText widgets support the HTML attributes and CSS style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-decoration) property, the value blink is not supported.