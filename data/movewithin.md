[📋 Table of Contents](../toc.md)

---

# movewithin

The extended trigger moveWithin is fired on the drag source when a drop with drop action Move occurs, if the drag & drop occurs within the same widget. 

    trigger moveWithin
    params
       string dragvalue : in
       string dropformat : in
       string itemvalue : in
       numeric numberofobjects : in
       numeric index : in
    endparams
    
    end ; trigger moveWithin

## Parameters

  * dragvalue returns the value of the dragged object 

  * dropformat returns the negotiated drop format 

  * itemvalue returns the value of the (tree) item on which the drop occurs; this value will be "" (empty string) if a drop occurs on a widget, for example on a picture widget 

For multiple drops:

  * numberofobjects returns the number of multiple objects being dropped 

  * index returns the numeric index, starting with 1, of the object being dropped 

## Widget

[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")