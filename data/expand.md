[📋 Table of Contents](../toc.md)

---

# expand

The extended trigger expand is fired when a tree item is expanded, so that its subordinate tree items are shown in the tree view. 

    trigger expand
    params
       string control: in ; TREE | LIST | KEYBOARD
       string item : in
    endparams
    
    end ; trigger expand

## Parameters

  * control returns:

    * TREE if the user clicked in the tree view 

    * LIST if the user clicked in the list view. 

    * KEYBOARD if the user performed a keyboard action 

  * item returns the value of the double-clicked item 

## Widget

Tree