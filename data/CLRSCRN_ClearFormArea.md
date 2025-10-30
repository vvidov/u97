[📋 Table of Contents](../toc.md)

---

# Clear Area

Indicates whether to clear the screen before and after running a form that runs another form.

Attribute | Value  
---|---  
Physical Property Name| CLRSCRN  
Property Type| boolean  
  
## Description

This property is relevant only in character mode. Use it to clear the screen before and after running a menu form which runs another form. 

If Clear Form Area is selected, all other open forms disappear when this form is run. Otherwise, the form is displayed in front of whatever else is present in the application window at the time (Default). 

To display a nonmovable component on top of another component, making it appear as part of the underlying component, clear this property.