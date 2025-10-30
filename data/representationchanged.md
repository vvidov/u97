[📋 Table of Contents](../toc.md)

---

# representationChanged

The extended trigger representationChanged is fired when the user ends an inline edit action by pressing Enter or Esc.

    trigger representationChanged
    params
       string itemValue : in
       string control : in ; TREE | LIST
       string newRepresentation : in
    endparams
    
    end ; trigger representationChanged

## Parameters

  * itemValue returns the value of the item that had its representation changed 

  * Control returns LIST if the item is changed in the list view , or TREE if the item is changed in the tree view 

  * newRepresentation returns the text entered by the user 

## Widget

Tree

## Description

A user can change the text of a node or leaf in a tree only if the tree widget property Inline Edit is TRUE. In this case, the extended trigger representationChanged is fired after the user completes the following sequence of actions:

  1. Selects a node or leaf in the tree

  2. Double-clicks the mouse or presses the F2 key to allow a change to be made

  3. Changes the text

  4. Presses the Enter or Esc key

**Related Information**  

[Inline Edit](INLINEEDIT_InlineEdit.md "Indicates whether the text of the nodes and leafs in the tree widget can be edited at run time.")