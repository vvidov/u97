[📋 Table of Contents](../toc.md)

---

# Define Tab Properties

Assign the pages that comprise the tab widget when it appears in Microsoft Windows. 

For information on tab widgets, see [Tab](Tab.md "The tab widget is a field-level widget that acts as a container for other forms, in which each tab contains a non-modal form \(contained form\) that, when activated, overlays the previous contained form.").

## Properties

Table 1. Widget Properties for utab Property  |  Physical name  |  Dynamic?   
---|---|---  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Fixed Tab Width](FixedWidth.md "The FixedWidth widget property determines whether the biggest label in tab set defines the tab size used for all tabs, or the tab size varies with its label.") |  FixedWidth |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Page Name and Tab Label Text](UUGENTABDUMVALREPVALUE.md "The Page Name is the name of the contained form or form instance name to be assigned as a tab page. The Tab Label Text is the text displayed on the tab at runtime.") |  These properties are not mapped to widget properties but are handled as a ValRep list. |  Yes   
[Multiple Rows](MULTI_MultipleRows.md "This widget property determines whether tabs are distributed over multiple rows if the width of all tabs together exceeds the width of the tab widget.") |  Multi |  No   
[Tab Position](TABPOS_TabPosition.md "The Tab Position widget property determines where the tab strip is located.") |  TabPos |  No   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  No   
|  [Style](STYLE_TabStyle.md "Determines the tab widget appearance when deployed on Windows Mobile.") |  Yes   
  
## How to

[Defining and Activating Tabs](Using_tab_wdigets.md "To use the tab widget, you need to create a main form that contains the tab widget, and one or more additional forms to contain the contents to be displayed in each tab page. You can then use Proc to activate the tab pages, set form focus, navigate between tabs, and control how tabs are closed. You can also dynamically control the appearance of the TabEx version of the tab widget")