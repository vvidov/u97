[📋 Table of Contents](../toc.md)

---

# open

The extended trigger open is fired when a tree node is opened, so that its subordinate tree items are shown in the list view. 

    trigger open
    params
       string control : in ; TREE | LIST
       string item : in
    endparams
    
    end ; trigger open

## Parameters

  * control returns TREE if the user clicked in the tree view or LIST if the user clicked in the list view 

  * item returns the value of the opened item 

## Widget

Tree