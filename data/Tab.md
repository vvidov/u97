[📋 Table of Contents](../toc.md)

---

# Tab

The tab widget is a field-level widget that acts as a container for other forms, in which each tab contains a non-modal form (contained form) that, when activated, overlays the previous contained form. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Tab   
Physical Widget Default Definition:  |  utab  
Standard Triggers: |  Value Changed You can use the Execute trigger of the parent form where the tab widget is drawn to initially activate all the forms that are called as tab pages. The values assigned to the pages in the tab widget comprise the ValRep for the widget. You can change the pages that are called, by changing the ValRep values.   
Extended Triggers: |  None   
Supported in Grid? |  No  
  
## Widget Properties

Table 1. Widget Properties for utab Property  |  Physical name  |  Dynamic?   
---|---|---  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Fixed Tab Width](FixedWidth.md "The FixedWidth widget property determines whether the biggest label in tab set defines the tab size used for all tabs, or the tab size varies with its label.") |  FixedWidth |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
Page Name and Tab Label Text |  These properties are not mapped to widget properties but are handled as a ValRep list. |  Yes   
[Multiple Rows](MULTI_MultipleRows.md "This widget property determines whether tabs are distributed over multiple rows if the width of all tabs together exceeds the width of the tab widget.") |  Multi |  No   
[Tab Position](TABPOS_TabPosition.md "The Tab Position widget property determines where the tab strip is located.") |  TabPos |  No   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  No   
|  [Style](STYLE_TabStyle.md "Determines the tab widget appearance when deployed on Windows Mobile.") |  Yes   
  
## Description

A tab widget is a collection of non-modal forms (contained forms) that overlay each other as they are made active. All the forms called by the tab widget must be explicitly activated using an activate statement. 

![Tip icon](../images/tip_icon.jpg)Tip: 

The TabEx widget is more flexible and customizable than the Tab widget. You can switch all existing Tab fields to use the TabEx widget by assigning the physical widget utabex to the logical widget Tab in the .ini  file. For example: 

     [widgets]
    ;Tab=utab   ; old mapping
    Tab=utabex  ; new mapping
    TabEx=utabex

## Contained Forms

The forms activated by the tab widget must have the Window Type set to Contained Form. This property automatically defines a form as non-modal and attached, and overlays the previous form. 

When defining and testing a tab widget, take into account the following points:

  * If you use the syntax definition NED to disable a contained form, the tab label is not dimmed. This is because the contained form is separate from the tab label.

  * You cannot make a contained form non-editable from the tab widget definition.

  * You cannot test a contained form individually. If you want to test a contained form separately from the tab widget, you must change the window type of the form from Contained Form to the relevant window type.

  * The contained forms in the tab widget are non-modal attached forms, so if a user changes a field or key field in a contained form, and then edits a field on the parent form, the Leave Modified Key and Leave Field triggers are _not_ activated. This is because the field does not lose focus and therefore cannot be validated. If there is an error, for example an illegal duplicate key is created, it will not be detected until the user tries to store the occurrence in the database.

To force field validation for each entity in a contained form, in the Form Loses Focus trigger, assign the primary and candidate key fields to themselves and write an explicit validateocc or validatekey statement. This forces Uniface to fill the field with values, so that you can explicitly perform the field validation. For example:
        
        ;trigger FormLosesFocus 
          PK1 = PK1
          PK2 = PK2
          validatekey

  * Uniface supports a two-phase close for Accept and Quit actions in attached component instances, and thus in contained forms. (By definition, a contained form is an attached instance.) 

Depending on the original request (Accept or Quit), the Accept or Quit operation or trigger of all involved tab instances is fired, starting with the child instances and then from the bottom up to the instance that originated the close request. If one of the involved instances leaves the Accept or Quit trigger with a negative value in $status the close sequence is canceled without closing any of the involved instances, even if some instances have already returned 0 in $status. Proc code in the Quit/Accept trigger of every instance determines whether the instance agrees to the close request.

  * The CLOSECONTEXT initialization setting determines whether a Quit request is sent to the contained form or the parent form when the Close caption button is clicked.

  * Panels are not shown in a contained form. If the form containing the tab widget has a panel, that panel will be used by the contained form. However, for user-defined buttons in the panel to work in the contained form, the operations also need to be defined in the Operations trigger of the individual contained forms.

**Related Information**  

Defining and Activating Tabs

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

[Attached Component Instances](closingAttachedInstances.md "Uniface uses a two-phase close mechanism for attached component instances.")