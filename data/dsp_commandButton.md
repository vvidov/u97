[📋 Table of Contents](../toc.md)

---

# CommandButton

The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.

Attribute  |  Value  
---|---  
Logical Widget Name  |  CommandButton CommandButton_updatable  
Physical Widget Name |  htmlinput(html:type=button;clientsyntaxcheck=false)[syntax=ned] htmlinput(html:type=button;clientsyntaxcheck=false)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on click  
Extended Triggers |  OnBlurexecuted when the field loses focus OnChangeexecuted when the field value is changed OnSyntaxErrorexecuted in response to the OnChange event in browser  
  
## Description

The CommandButton comes in two versions:

  * CommandButtonfield value cannot be modified at runtime. The field syntax is set to NED (non-editable) in usys.ini.

  * CommandButton_updatablefield value can be changed at runtime using the Uniface JavaScript API (setValue). 

The Detail trigger determines the action that is executed when the button is clicked. 

## Widget Properties

The widget supports the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-decoration) property, the value blink is not supported.