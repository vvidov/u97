[📋 Table of Contents](../toc.md)

---

# Form Container

The form container is a field-level widget that contains a non-modal form. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  FormContainer  
Physical Widget Default Definition:  |  ucontainer  
Standard Triggers: |  Nonev  
Extended Triggers: |  Resized  
Supported in Grid? |  No  
  
## Description

You can use the form container widget to embed a non-modal form within another form. For example, you can: 

  * Dynamically display different forms within a parent form.

  * Display multiple instances of the same form within a parent form.

  * Embed tabs within a parent form. 

  * Display the same entity more than once in a form without the use of component subtypes. 

The contained form can itself have a form container widget, thereby providing multiple levels of form nesting. 

A form that is embedded using the form container widget: 

  * Must have its Window Type property set to Contained Form. This property automatically defines a form as non-modal and attached, and overlays the previous form.

  * Must be explicitly activated using an activate Proc statement. 

  * Can only be assigned to the form container by its instance name. 

The value of the form container widget must be an instance name, not a form name. Although the instance name can be assigned using the Initial Value property of the field, it is more typically assigned in Proc. 

If the form container widget has no value, nothing is displayed, and the field cannot have focus.

## Activating and Deactivating Embedded Forms

An embedded form must first be activated and then assigned to a form container. You can choose to activate all required instances at once, or you can instantiate and assign instances as required. 

Unassigning a form instance does not delete or deactivate it. To delete an embedded form instance from memory, use deleteinstance, or fire its Quit or Accept trigger with default behavior. 

![Note icon](../images/note_icon.gif)Note: The form instance will not be deleted if you write return (-1) in the Quit trigger. 

The instance name can be reused, but the embedded form must be activated again before it can again be assigned to the form container widget.

## Example: Activating and Assigning an Embedded Form

For example, the following code in the Execute trigger of a parent form creates and activates a new instance of CHILDFORM, assigns it to the form container widget field FORMCON_FLD, and gives it focus:

     ; Execute trigger of parent form
    newinstance "CHILDFORM", "ChildForm_1"
    activate "ChildForm_1".EXEC()
    FORMCON_FLD = "ChildForm_1"
    setformfocus "ChildForm_1"
    edit

## Focus and Triggers

The form container widget itself is display-only; none of its triggers are activated by editing the contents of the embedded form. It has an extended trigger that fires when the widget is resized by the user or by Proc code. 

It is not possible for the form container widget to get focus. If no form instance has been assigned to the form container widget, focus remains with the parent form, even if the user clicks on the form container field. 

Only the embedded form itself can have focus, and it must get this directly by a user mouse click, or the setformfocus statement. 

Once an embedded form has been activated and assigned to a form container widget, the embedded form's triggers can be fired, including Form Gets Focus and Form Loses Focus.

When an embedded form is unassigned or deactivated, focus is returned to the parent form. 

## Layout

At runtime, when the instance name is assigned to the form container field, the embedded instance is displayed at the location of the form container field in the layout of the parent. 

The embedded form has its own layout management. If the embedded form is smaller than the area of the form container widget, it is stretched to fit the container's area. If the embedded form is too large to fit in area of form container widget, scrollbars are displayed on the borders of the form container. 

The size of the form container can be changed if its Attach property is set. After the parent form is resized, the Resized extended trigger is fired, with the new widget dimensions as input parameters. You can add code to this trigger that displays a different form that is more appropriate to the new size.

## Widget Properties

Table 1. Form Container Widget Properties Property  |  Physical Property Name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  attach |  Yes  
Frame |  frame |  No  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes