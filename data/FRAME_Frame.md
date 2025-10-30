[📋 Table of Contents](../toc.md)

---

# Frame

Determines whether a border is displayed around the widget at run time. 

Frame=True | False

Value  |  Description  
---|---  
True |  Border is displayed.   
False |  Border is not displayed.   
  
Physical Property Name |  Frame  
---|---  
Default value |  Depends on widget  
Dynamic? |  Depends on widget  
Supported in Grid? |  No  
Dependencies: |  When True, other properties can be used to style the border.  
  
## Description

When the Frame property is True, the appearance of the frame is determined by the 3-D Effect property. If 3-D Effect is False, the border is 1-pixel wide and the color is determined by Windows. If 3-D Effect is True, a three-dimensional border is displayed.

## Edit Box and Rich Edit Box

In the Edit Box and Rich Edit Box widgets, the Frame property can be changed dynamically in Proc, but only if the 3-D Effect property is false when the form is initialized (for example, in the widget properties dialog or before an edit statement in the Execute trigger). It is not possible to change the 3D property dynamically, so you cannot apply a 3D appearance to a border that is dynamically applied.

     ; toggle Frame property
    if ($properties(FLD1) = "frame=false")
      $properties(FLD1) = "frame=true"
    else
      $properties(FLD1) = "frame=false"
    endif

## Drop Down List

For the drop-down list widget, the border is displayed only if both the Frame and Dynamic properties are True, and the field does not have focus. In this case, it is possible to set the color of the border using the Frame Color property. 

## TabEx

For the Tabex widget, it is possible to specify the width and color of the border using the Frame Width and Frame Color properties.

## Applies To

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")
  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")
  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")
  * [Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")
  * [Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.")
  * HTML Widget
  * List Box
  * Map
  * Meter
  * Month Calendar
  * OCX Container
  * OLE Container
  * Output Box
  * Radio Group
  * Rich Edit Box
  * Slider
  * Spin Button
  * TabEx
  * Tree

**Related Information**  

[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.")

[Frame Width](FrameWidth.md "Width of the border around the widget in pixels. Default is 1 pixel.")

[Frame Color](FrameColor.md "The FrameColor widget property determines the color of the frame around the widget, if a frame is specified.")