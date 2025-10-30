[📋 Table of Contents](../toc.md)

---

# Grid

An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Egrid  
Physical Widget Default Definition:  |  egrid(font=editfont;labelfont=editfont)  
Standard Triggers: |  None  
Extended Triggers: | 

  * [ColumnHeader_LClicked](ColumnHeader_LClicked.md "The extended trigger ColumnHeader_LClicked is fired whenever the user left-clicks a column header of the grid widget.")
  * RowHeader_LClicked
  * [CornerButton_LClicked](CornerButton_LClicked.md "The CornerButton_LClicked trigger is activated when the user clicks the corner button of the grid widget., with or without any combination of the Shift, Alt, and Control keys.")
  * [Column_Resized](Column_Resized.md "The extended trigger Column_Resized is fired when the user resizes the column width with the mouse or when a column is made visible with the $columnsyntax. It is not fired when the size is changed with the columnwidth entity property.")
  * Viewport_Resized

|   
  
## Description

The grid widget represents the data of an entity in a grid. The rows of the grid represent the occurrences and the columns represent the fields. 

![Note icon](../images/note_icon.gif)Note: The grid widget is not intended for extremely large numbers of rows or columns, for example more than 60,000-120,000 cells. If the grid becomes too large, Uniface may exit without warning. It is difficult to give a precise maximum, because the performance can depend on the platform, the amount of memory available, the type of widgets used, as well as the number of entities retrieved.

When using the grid widget, ensure that you use a stepped hitlist when retrieving data, and that the step size is greater than 0. By default it is 10, but it can be changed for many databases by setting the step size connector option in the assignment file. For example:

     USYS$MSS_PARAMS step size = 15

Steps are executed until the visible area is filled with data or until the database is exhausted.

![Note icon](../images/note_icon.gif)Note: If the step size is set to 0, or you use a command such as store/complete or $hits, the hitlist is completed and all occurrences are loaded into the grid. This can dramatically affect performance and even crash the application if the total memory used by this action exceeds 2 GB. 

The cells of the grid inherit properties and behavior of the fields they represent, such as data type, characteristics, syntax, layout, trigger activation, and cell representation (field-level widget type). 

To change the runtime behavior of the grid, you can use $entityproperties to modify the grid widget properties, $fieldproperties to change widget properties for fields, and $columnsyntax to change the field syntax attributes. For example, the following Proc hides the row headers and row numbers of the grid and displays borders around each field.

     $entityproperties = "RowHeadersVisible= F;ROWNUMBERING = F;FIELDBORDERS = T"

## Restrictions

The grid widget has the following restrictions: 

  * Available for entities only on form components. 

  * Does not support Unifields

  * Does not work for inner entities. 

  * Does not show fields of inner entities. 

  * Does not support included entities. 

  * Does not support right-to-left fields.

  * Does not support the Default and Cancel role for the command button cell representation

  * Does not support images on command buttons

  * When printing the grid data, you get the behavior and output of the underlying multi-occurrence entity.

  * Structure editor function ^ZOOM is not supported.

## Layout Management

You can resize the grid at run time to see more or fewer rows and columns of data. Resizing to see more rows automatically retrieves more occurrences from the database. You can also resize the width of columns and height of rows to optimally divide the data of the entity on the form. 

The column sizes are stored in the registry and are automatically restored the next time the form is started. However, the layout of the grid is only stored when all columns have a size. This ensures that columns that may have been hidden (by $columnsyntax) are visible when the form is restarted. Row heights are not restored. 

In a resizable form, it is usually preferable to have the grid widget resize in relation to the form. To achieve this, you need to use split bars to define the non-resizable areas, and use the Attach to Window widget properties to control in which directions a grid widget can be resized. For more information, see Using the Grid Widget. 

## Supported Field-Level Widgets

Widgets that are not supported in the grid widget are mapped to edit box cell representations. A _cell representation_ is the user interface for fields in a Grid widget. It is comparable to its equivalent field-level widget, but some widget properties are not supported in the grid. For more information, see Widgets and Properties Supported in Grid Widget.

The following widgets are supported and are mapped to cell representations with similar behavior. 

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")

  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")

  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * Picture

  * Spin Button

You can dynamically change the widget type of a cell representation of a field in the grid using the $fieldproperties Proc function, for example: 

     $fieldproperties("FLD.ENT")="WIDGETTYPE=PICTURE"

![Note icon](../images/note_icon.gif)Note: This functionality works only for cell representations of fields in a grid, not for any other fields. 

## Widget Properties

Grid properties control the look and feel of those parts of the grid that are _not_ part of a specific column, row, or cell. 

Grid widget properties for cells are inherited indirectly from the properties of related objects, such as the associated entity and fields, and some are not directly modifiable.

Grid cell representation properties control the look and behavior of a cell, depending on the widget type represented by the cell. For more information about the cell representation properties, see the corresponding field-level widget.

Table 1. Grid Widget Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[AutoSizeableColumn](AutoSizeableColumn.md "Automatically resize the specified column in the grid when the form is resized.") |  AutoSizeableColumn |  No   
[Column Headers](columnHeadersVisible_ShowColumHeaders.md "Specify whether column headers are displayed") |  ColumnHeadersVisible |  No   
[ColumnWidth](ColumnWidth.md "Width of one or more columns in the grid widget.") |  ColumnWidth |  Yes   
Disable Native Navigation |  KttOnly |  No   
[Field Borders](fieldBorders.md "Specify whether all fields on the grid widget should have borders.") |  Fieldborders |  Yes   
[BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.") |  BorderType |  Yes   
[BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.") |  BorderColor |  Yes   
[Border Width](BorderWidth.md "The BorderWidth widget property defines the line width \(in pixels\) of the border that is displayed around the widget if the Frame property is selected.") |  BorderWidth |  Yes   
Horizontal Lock |  Hlock |  Yes   
Keep Layout State |  KeepLayout |  No   
Label Font (for headings)  |  LabelFont |  No   
Row Headers |  RowHeadersVisible |  No   
Row Height |  RowHeight |  Yes   
[Current Occurrence Row Height](CurrOccRowHeight.md "Set the row height of current occurrence in a Grid widget.") |  CurOccRowHeight |  Yes   
Row Numbering |  RowNumbering |  No   
Vertical Alignment |  Valign |  Yes   
Vertical Lock |  Vlock |  Yes   
[AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  AttachMargin |  Yes  
  
**Subtopics**

  * Widgets and Properties Supported in Grid Widget  
The Check Box, Color Box, Combo Box, Command Button, Drop-Down List, Edit Box, Picture, and Spin Button are supported in the Grid widget, but many of their properties are not.

**Proc**  

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$columnsyntax](columnsyntax.md "Set or return the syntax attributes for the field displayed in a column of a grid or multi-occurrence list.")

**Related Information**  

Using the Grid Widget