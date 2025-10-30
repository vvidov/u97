[📋 Table of Contents](../toc.md)

---

# doubleclick

The extended trigger doubleclick is fired when the user double-clicks a tree or list item. 

    trigger doubleClick
    params
       string control : in ; TREE | LIST | KEYBOARD
       string item : in
    endparams
    
    end ; trigger doubleClick

## Parameters

  * control returns:

    * TREE if the user clicked in the tree view 

    * LIST if the user clicked in the list view 

    * KEYBOARD if the user performed a keyboard action 

  * item returns the value of the double-clicked item 

## Widget

Tree