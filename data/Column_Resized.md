[📋 Table of Contents](../toc.md)

---

#  Column_Resized

The extended trigger Column_Resized is fired when the user resizes the column width with the mouse or when a column is made visible with the $columnsyntax. It is not fired when the size is changed with the columnwidth entity property. 

     trigger Column_Resized
    params
     String  columnName       : in
     numeric viewportWidthPx  : in
     string  columnWidthsPx   : in
    endparams
    
    ;your code here
    
    end

## Parameters

  * columnNamefully-qualified field name of the column resized with the mouse or made visible/hidden by the $columnsyntax. 

  * viewportWidthPx viewport width, in pixels, excluding the row header and scroll bar. 

  * columnWidthsPx Uniface list of column width pairs, excluding the hidden columns. List items are formatted as follows usin GOLD ; as the separator: 

Columnname=Pixels {;Columnname=Pixels}

## Widget

Grid

## Example: Changing the Column Width

The following Proc code changes the column width of a column that was not resized to fit the view port.

     trigger Column_Resized 
    params 
       string  columnName       : in 
       numeric viewportWidthPx  : in 
       string  columnWidthsPx   : in 
    endparams
    variables
       string col1, col2, name1, name2, colWid, entProp
       numeric width1, width2
    endvariables
    
       ; get first column info.
       col1 = $itemnr(1, columnWidthsPx)
       name1 = $idpart(col1)
       width1 = $valuepart(col1)
    
       ; get second column info.
       col2 = $itemnr(2, columnWidthsPx)
       name2 = $idpart(col2)
       width2 = $valuepart(col2)
    
       ; change the column width to fit the view port.
       if (columnName = name1)
          width2 = viewportWidthPx - width1
       else
          width1 = viewportWidthPx - width2
       endif
    
       ; create the column list.
       putitem/id colWid, name1, "%%width1%%%px"
       putitem/id colWid, name2, "%%width2%%%px"
    
       ; get current entity properties.
       entProp = $entityproperties(ENT.MODEL)
    
       ; delete the current columnwidth property.
       delitem/id entProp, "columnwidth"
    
       ; add the new columnwidth property.
       putitem/id entProp, "columnwidth", colWid
    
       ; set entity properties.
       $entityproperties(ENT.MODEL) = "%%entProp"
    
    end ; trigger Column_Resized

**Related Information**  

Viewport_Resized