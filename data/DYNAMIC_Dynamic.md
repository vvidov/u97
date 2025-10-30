[📋 Table of Contents](../toc.md)

---

# Dynamic

Determines how the widget is displayed if the field does not have focus. 

Attribute |  Value  
---|---  
Physical Property Name| Dynamic  
Property Type| boolean  
Dynamic?| Depends on widget  
Default| False  
  
## Values

Value |  Description  
---|---  
True |  For the Edit Box or Rich Edit Box widget, if scrollbars are enabled, they are displayed only when the field does has focus. For the Drop-Down List widget, the drop-down arrow is displayed only when the field has focus.   
False |  For the Edit Box or Rich Edit Box widget, if scrollbars are enables, they are always displayed, whether the filed has focus or not.  For the Drop-Down List widget, the drop-down arrow is always displayed.  
  
## Description

For the Edit Box and Rich Edit Box widgets, this property is can be set dynamically in Proc. For Drop Down List widgets, it can only be set declaratively in the Properties dialog.

## Drop-Down List

For Drop-down List widgets, if Dynamic is True, the properties Frame, 3D and FrameColor properties are applied only when the field does not have focus.

## Applies To

  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")

  * Edit Box

  * Rich Edit Box