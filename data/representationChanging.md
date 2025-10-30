[📋 Table of Contents](../toc.md)

---

# representationChanging

The extended trigger representationChanging is fired when the user starts to edit a node or leaf in the tree widget.

    trigger representationChanging
    params
      string itemValue: in
    endparams
    
    end ; trigger representationChanging

## Parameters

itemValue returns the value of the item that is being changed

## Description

A user can change the text of a node or leaf in a tree only if the tree widget property Inline Edit is TRUE. In this case, the extended trigger representationChanging is fired after the user completes the following sequence of actions:

  1. Selects a node or leaf in the tree

  2. Double-clicks the mouse or presses the F2 key to allow a change to be made

The value of the ValRep item being edited is passed to the trigger. 

The representationChanging trigger is can be useful if you need to lock the occurrence being edited.

**Related Information**  

[Inline Edit](INLINEEDIT_InlineEdit.md "Indicates whether the text of the nodes and leafs in the tree widget can be edited at run time.")