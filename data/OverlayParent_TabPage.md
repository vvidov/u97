[📋 Table of Contents](../toc.md)

---

# Overlay Parent

Name of a contained form instance that the current form will overlay.

Attribute  |  Value   
---|---  
Physical Property Name  |  TabPage  
Property Type  |  String   
Dynamic?  |  No  
Default  |  None   
Valid Values  |  Contained form instance name   
  
## Description

Use the Overlay Parent property to set a specific contained form instance, such as a tab page, as the parent of the overlay form. This ensures that the current form is only displayed over the specified parent, and disappears when focus is switches to another form instance (for example, to another tab in the tab widget).

This property can only be set when Overlay Previous Form is true.

**Related Information**  

[Overlay Previous Form](MOVABLE_OverlayPreviousForm.md "Specify whether the form can be moved.")