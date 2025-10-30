[📋 Table of Contents](../toc.md)

---

# collapse

The extended trigger collapse is fired when a tree item is collapsed, so that its subordinate tree items are no longer shown in the treeview. 

    trigger collapse
    params
       string control: in ; TREE | LIST | KEYBOARD
       string item: in
    endparams
    
    end ; trigger collapse

## Parameters

  * control returns: 

    * TREE if the user clicked in the tree view 

    * LIST if the user clicked in the list view 

    * KEYBOARD if the user performed a keyboard action 

  * item returns the value of the collapsed item. 

## Widget

Tree