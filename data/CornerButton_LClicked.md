[📋 Table of Contents](../toc.md)

---

# CornerButton_LClicked

The CornerButton_LClicked trigger is activated when the user clicks the corner button of the grid widget., with or without any combination of the `[Shift]`, `[Alt]`, and `[Control]` keys. 

     trigger CornerButton_LClicked
    params
       numeric shiftKey : in
    endparams
    
    end ; trigger CornerButton_LClicked

## Parameters

  * shiftKeyreturns an integer that indicates whether the `[Shift]`, `[Alt]`, `[Control]`, or a combination of these keys, is pressed, when the corner button is clicked.

Table 1. Values returned in shiftKey Value of shiftKey  |  Meaning  
---|---  
0 |  No keys pressed  
1 |  Shift   
2 |  Ctrl   
3 |  Shift+Ctrl   
4 |  Alt  
5 |  Shift+Alt   
6 |  Ctrl+Alt   
7 |  Shift+Ctrl+Alt  
  
## Widget

Grid