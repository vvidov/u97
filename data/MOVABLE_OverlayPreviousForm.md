[📋 Table of Contents](../toc.md)

---

# Overlay Previous Form

Specify whether the form can be moved.

Attribute  |  Value   
---|---  
Physical Property Name  |  MOVABLE  
Property Type  |  Boolean   
Dynamic?  |  No   
Default  |  False if Window Type is Normal; True if it is Contained  
Valid Values  |  True | False  
  
## Description

When Overlay Previous Form to True, be aware of the following:

  * The Overlay Previous Form property cannot be used in combination with the Caption, Resizable, or System Menu properties. 

  * Panels are not shown on an overlay form. If the underlying form has a panel, that panel will be used by the overlay form. However, for user-defined buttons to work in the overlay form, the operations also need to be defined in the Operations trigger of the overlay form.

  * If the underlying form contains one or more split bars, the overlay form is attached to a split bar and window borders. This can affect the size and position of the overlay form. 

**Related Information**  

Overlay Parent

System Menu

Resizable

Caption