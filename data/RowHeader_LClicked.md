[📋 Table of Contents](../toc.md)

---

# RowHeader_LClicked

The extended trigger RowHeader_LClicked is fired whenever the user left-clicks a row header of the grid widget.

    trigger RowHeader_LClicked
    params
       numeric rowNumber : in
       numeric shiftKey : in
    endparams
    
    end ; trigger RowHeader_LClicked

## Parameters

  * rowNumber returns the occurrence number of which the row header is clicked

  * shiftKey returns whether the Shift, Alt, Control, or a combination of these keys, is pressed, when the row header is clicked, as shown in the table.

Table 1. Values returned in shiftKey shiftKey  |  Shift |  Control |  Alt  
---|---|---|---  
0 |  Not pressed  |  Not pressed  |  Not pressed   
1 |  Pressed  |  Not pressed  |  Not pressed   
2 |  Not pressed  |  Pressed  |  Not pressed   
3 |  Pressed  |  Pressed  |  Not pressed   
4 |  Not pressed  |  Not pressed  |  Pressed   
5 |  Pressed  |  Not pressed  |  Pressed   
6 |  Not pressed  |  Pressed  |  Pressed   
7 |  Pressed  |  Pressed  |  Pressed   
  
## Widget

[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.")

    trigger RowHeader_LClicked
    params
       numeric rowNumber : in
       numeric shiftKey : in
    endparams
    ; select occurrences based on the clicked row
    
    setocc "<$entname>", rowNumber
    
    end ; trigger RowHeader_LClicked