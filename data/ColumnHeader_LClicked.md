[📋 Table of Contents](../toc.md)

---

# ColumnHeader_LClicked

The extended trigger ColumnHeader_LClicked is fired whenever the user left-clicks a column header of the grid widget.

    trigger ColumnHeader_LClicked
    params
       string fieldName : in
       numeric shiftKey : in
    endparams
    
    end ; trigger ColumnHeader_LClicked

## Parameters

  * fieldName returns the field name of which the column header is clicked

  * shiftKey returns whether the Shift, Alt, or Control, or a combination of these keys, is pressed, when the column header is clicked, as shown in the table.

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

Grid

The following Proc code orders the occurrences in the hit list based on the clicked column header:

    trigger ColumnHeader_LClicked
    params
       string fieldName: in
       numeric shiftKey : in
    endparams
    ; sort occurrences based on the clicked column
    if ($sortOrder$ = "%%fieldName%%%:a")
       $sortOrder$ = "%%fieldName%%%:d"
    else
       $sortOrder$ = "%%fieldName%%%:a"
    endif
    
    sort/e "<$entname>", $sortOrder$
    $prompt = fieldName
    
    end ; trigger ColumnHeader_LClicked