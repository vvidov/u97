[📋 Table of Contents](../toc.md)

---

# PopupRect

Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.

PopupRect="xpos{px}, ypos{px}, xsize{px}, ysize{px} "

Table 1. Values  Value  |  Meaning   
---|---  
xpos, ypos xpospx, ypospx |  Starting position of the popup window, expressed as 0, positive, or negative numbers relative to the top left corner of the widget; in character cells by default, or in pixels if px is specified.   
xsize, ysize xsizepx , ysizepx |  Dimensions of the popup rectangle; in character cells by default, or in pixels if px is specified.  xsize and ysize can be 0 or larger, but not negative.  
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  None  
  
## Description

The PopupRect property provides precise control for positioning a popup form. 

By default, a popup form is anchored to the bottom left corner of a field and drops down to the right. The anchor corner and direction can be changed with the form's Position property, but the popup window always appears outside the widget boundaries. This not always fine-grained enough. You may want to overlay the contents of a field, or display a popup inside a large field.

When PopupRect is defined, it is used as an anchor for the popup form, instead of the widget boundaries. The top left corner of the rectangle can be inside or outside the widget. 

The PopupRect property can only be set in Proc, using $fieldproperties.

## Example: Setting PopupRect

The following Proc sets the PopupRect property for field WID, and displays a form in a drop-down window.

     ;Detail trigger of WID field
    newinstance "POPUPFRM", "Popup", "windowtype=popup"
    $fieldproperties(FLD1) = "popuprect=5,1,100px,10px"
    activate "Popup"

Figure 1. Popup Window for Popup Rectangle in Field  
![Popup Window for Popup Rectangle in Field](../images/popupRectA.png)

## Applies To

All widgets except the Grid widget.

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")
  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")
  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")
  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")
  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * [Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.")
  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")
  * [Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.")
  * [HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).")
  * [List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.")
  * [Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.")
  * [Meter](Meter.md "The meter widget displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge.")
  * [Month Calendar](monthCalendar.md "The calendar widget displays a month calendar to enable the user to select a date.")
  * [OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")
  * [OLE Container](OLE_Container.md "The OLE container widget allows you to embed or define links to OLE objects in your Uniface applications.")
  * [Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.")
  * [Picture](Picture_1.md "The picture widget displays an image.")
  * Radio Group
  * Rich Edit Box
  * Slider
  * Spin Button
  * Tab
  * TabEx
  * Tree

**Related Information**  

Popup Window

[Position](PopupPosition.md "Defines the position of a popup window, relative to its anchor field or to a popup rectangle defined for the field.")