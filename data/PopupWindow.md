[📋 Table of Contents](../toc.md)

---

# Popup Window

A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.

## Description

![Note icon](../images/note_icon.gif)Note: Popup forms are not supported in the grid widget. The grid widget and its field cells cannot be used to anchor the popup form.

Popup windows can be set declaratively when defining a form, or in Proc. It is possible to display any form in a popup window by setting the WindowType (and other properties) using the newinstance Proc statement. For example:

     ;DETAIL trigger of FLD1
    newinstance "DETAIL_FRM", "Details", "windowtype=popup"
    activate "Details"

  * If WindowType is an empty string or illegal value, the popup window is not activated. 

  * If WindowType is not specified, the form's default or declared window type is used. If the Position and AutoClose properties are also specified, they are ignored, unless the form was declared as a popup window. 

Thus, given the following newinstance command, if A_FORM has Window Type Normal, the position and autoclose properties do not work. If Window Type is Popup, they do.
        
        newinstance "A_FORM", "popupForm" ,"position=BOTTOMRIGHT_UPRIGHT;autoclose=T"

## Popup Window Properties

When a form is defined as a popup form, either in its definition or in the newinstance statement, the following properties are set to the indicated default values:

Property |  Value  
---|---  
[Auto Close](AutoClose.md "Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.") |  True  
Caption |  False  
[Iconize](iconize_CanIconize.md "Determines whether the user can minimize the form or application window can be minimized at run time, and enables the Minimize/Restore button in the title bar.") |  False  
[Close](close_CanClose.md "Determines whether the user can close the form window by clicking the Close button in the title bar.") |  False  
Resizable |  False  
[Modality & Attachment](MODALITY_AND_ATTACHMENT.md "Specify the modality of a form, and whether it is attached or detached to its parent.") |  Non-modal, Detached  
[Overlay Previous Form](MOVABLE_OverlayPreviousForm.md "Specify whether the form can be moved.") |  True  
[Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.") |  False  
[Position](PopupPosition.md "Defines the position of a popup window, relative to its anchor field or to a popup rectangle defined for the field.") |  BOTTOMLEFT_DOWNRIGHT  
[InheritWinProps](InheritWinProps.md "Determines whether the popup window inherits the window properties that have been explicitly defined for the form.") |  False  
[FieldName](FieldName.md "The field that the popup form is bound to.") |  CurrentField  
  
It is possible to set the values of the FieldName, AutoClose, Position, and InheritWinProps by specifying them as instance properties in the newinstance Proc statement. It is not possible to change the other properties. However, if the InheritWinProps property is True, window properties that are explicitly set are inherited from the form definition and are not changed to the popup defaults. 

## Example: Popup Window with Title Bar

For example, assume that you have defined a normal form and selected the Caption and Close window properties. If you activate it as a popup window and set InheritWinProps=true, the resulting popup form will have a title bar and a close button.

     newinstance "A_FORM", "popupForm" ,"position=BOTTOMRIGHT_DOWNLEFT;InheritWinProps=T"
    activate "popupForm"

![Popup form with inherited properties](../images/popupFormInheritWinProps.png)

![Note icon](../images/note_icon.gif)Note: A popup form with a title bar opens according to its Position property but will not move with its anchor. If the parent field, rectangle, or form is moved, the opened popup form with title bar stays where it is. It does not move with its parent field. This is contrast to other popup forms, which remain with the parent field and move with it when the field or form is moved.

## Cascading Popup Windows

It is possible for one popup form to activate another, creating a cascading chain of popup forms. 

If the Auto Close property is True, a popup form that loses focus to a form further down the chain does not close. If it loses focus to a popup form which is further up the chain, all popup windows below the form with focus are closed.

This can be useful if you want to create a field-related popup menu, for example. 

## Anchor Field of the Popup Window

The popup window uses the current field as its anchor and should be started from a field-level trigger, such as the Detail trigger. At runtime, if no active field can be found when the form instance is created, the popup specification is ignored and an error is returned in Proc. 

You can explicitly define the parent field for the popup window using the FieldName window property:

     ;DETAIL trigger of FLD1
    newinstance "DETAIL_FRM", "Details", "windowtype=popup;fieldname=FLD1"
    activate "Details"

## Position of the Popup Window

The position of the popup window is determined by: 

  * The location of its associated field, including how close it is to the edge of the screen. If the field is too close to the boundaries of the screen for the popup window to be displayed as configured, its position is reversed so that it is still displayed. 

  * The value of the Position window property, if specified. This property defines a position relative to the widget boundaries, or to a popup rectangle that is defined for the widget. By default, it is BOTTOMLEFT_DOWNRIGHT, so a popup window is displayed below the field, starting from the bottom left corner. For more information, see [Position](PopupPosition.md "Defines the position of a popup window, relative to its anchor field or to a popup rectangle defined for the field.").

  * The value of the PopupRect widget property, if specified. This property defines a rectangle that can be used as anchor point for the popup window instead of the widget boundaries. It is especially useful for large widgets, where you want the popup form to be displayed somewhere within the widget boundaries, but it can also be displayed outside the widget or even outside the application window. For more information, see [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.").

  * The presence of a title bar. A popup form with a title bar opens according to its Position property but will not move with its anchor. Since it can be moved by the user, it remains wherever it was opened or positioned, even if the parent field or window is moved. (A popup form has a title bar if its parent component has a title bar and it was started with the InheritWinProps property set to True.)

**Related Information**  

[Popup Forms](PopupForms.md "Popup forms are displayed as secondary windows that are anchored to a field, although their position is completely configurable. They can be used in situations where you want to display or gather a limited amount of data, for example, in a ribbon bar or super tooltip.")

[Defining Popup Forms](DefiningPopupForms.md "Use the Window Type and other component instance properties to define a popup form.")

[newinstance](newinstance.md "Creates a new instance of a component.")