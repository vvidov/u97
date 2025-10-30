[📋 Table of Contents](../toc.md)

---

# Define Grid Properties

Define the properties of the grid widget.

The grid widget is available only for entities. For details, see [Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.").

## Properties

Table 1. Grid Widget Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[AutoSizeableColumn](AutoSizeableColumn.md "Automatically resize the specified column in the grid when the form is resized.") |  AutoSizeableColumn |  No   
[Column Headers](columnHeadersVisible_ShowColumHeaders.md "Specify whether column headers are displayed") |  ColumnHeadersVisible |  No   
[ColumnWidth](ColumnWidth.md "Width of one or more columns in the grid widget.") |  ColumnWidth |  Yes   
[Disable Native Navigation](KttOnly_DisableNativeNavigation.md "Disable the use of arrow keys for navigating between grid cells.") |  KttOnly |  No   
[Field Borders](fieldBorders.md "Specify whether all fields on the grid widget should have borders.") |  Fieldborders |  Yes   
[BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.") |  BorderType |  Yes   
[BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.") |  BorderColor |  Yes   
[Border Width](BorderWidth.md "The BorderWidth widget property defines the line width \(in pixels\) of the border that is displayed around the widget if the Frame property is selected.") |  BorderWidth |  Yes   
[Horizontal Lock](Hlock_HorizontalLock.md "Number of the column where displayed grid data is locked. All columns to the left are also locked; all columns to the right can be viewed by scrolling.") |  Hlock |  Yes   
[Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.") |  KeepLayout |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") (for headings)  |  LabelFont |  No   
[Row Headers](RowHeadersVisible_ShowRowHeaders.md "Specify whether row headers are to be displayed.") |  RowHeadersVisible |  No   
[Row Height](RowHeight.md "Height of all rows in a Grid widget.") |  RowHeight |  Yes   
[Current Occurrence Row Height](CurrOccRowHeight.md "Set the row height of current occurrence in a Grid widget.") |  CurOccRowHeight |  Yes   
[Row Numbering](RowNumbering_ShowRowHeadingsNumbering.md "Specify whether row numbers are displayed if Show Row Heading is enabled.") |  RowNumbering |  No   
Vertical Alignment |  Valign |  Yes   
Vertical Lock |  Vlock |  Yes   
[AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  AttachMargin |  Yes  
  
## How to

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

**Related Information**  

[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.")