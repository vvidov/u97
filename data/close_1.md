[📋 Table of Contents](../toc.md)

---

# close

The extended trigger close is fired when a tree node is closed, so that its subordinate tree items will no longer be shown in the list view. 

    trigger close
    params
       string control : in ; TREE | LIST | KEYBOARD
       string item : in
    endparams
    
    end ; trigger close

## Parameters

  * control returns:

    * TREE if the user clicked in the tree view 

    * LIST if the user clicked in the list view 

    * KEYBOARD if the user performed a keyboard action 

  * item returns the value of the closed item. 

## Widget

Tree