[📋 Table of Contents](../toc.md)

---

#  Viewport_Resized

The extended trigger Viewport_Resized enables you to react to changes made when the form or grid widget is resized.

     trigger Viewport_Resized
    params
      numeric widthPx         : in
      numeric heightPx        : in
      string  columnWidthsPx  : in
    endparams
    
    ; your code here
    
    end; Viewport_Resized

## Parameters

  * widthPxwidth of the grid's viewport in pixels. 

![Note icon](../images/note_icon.gif)Note: The viewport is considered to be all the visible content of the grid, excluding the row headers, columns headers, and scroll bar.

  * heightPxviewport height in pixels excluding the column header, scroll bar. 

  * columnWidthsPxUniface list of column width pairs, excluding the hidden columns. List items are formatted as follows using GOLD ; as the separator: 

Columnname=Pixels {;Columnname=Pixels}

## Trigger Activation

The Viewport_Resized trigger is fired when: 

  * The form containing the widget is started or loaded into form container

  * The Grid widget (excluding row headers, column headers, and scroll bars) is resized.

  * The width of a flat border that is displayed around the grid is resized. For more information, see [Border Width](BorderWidth.md "The BorderWidth widget property defines the line width \(in pixels\) of the border that is displayed around the widget if the Frame property is selected.").

## Widget

[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.")

**Related Information**  

[Column_Resized](Column_Resized.md "The extended trigger Column_Resized is fired when the user resizes the column width with the mouse or when a column is made visible with the $columnsyntax. It is not fired when the size is changed with the columnwidth entity property.")