[📋 Table of Contents](../toc.md)

---

# Reposition

Determines whether a popup window is automatically repositioned if the specified position is outside the screen boundaries. 

Reposition= True | False

Example: "reposition=F"

Value  |  Description  
---|---  
True |  Popup window is repositioned if the specified position is outside the screen boundaries.  
False |  Popup window is not repositioned.   
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  Applicable only if windowtype=popup  
  
## Description

Set Reposition to False if the size of the popup window is smaller than the field to which it is attached. 

## Applies To

  * [Popup Window](PopupWindow.md "A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.")

**Related Information**  

[Popup Window](PopupWindow.md "A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.")

[$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")