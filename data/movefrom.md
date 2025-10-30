[📋 Table of Contents](../toc.md)

---

# movefrom

The extended trigger movefrom is fired on the drag source when a drop with drop action Move occurs. 

    trigger moveFrom
    params
       string dragvalue : in
       string dropformat : in
       numeric numberofobjects : in
       numeric index : in
    endparams
    
    end ; trigger moveFrom

## Parameters

  * dragvalue returns the value of the dragged object 

  * dropformat returns the negotiated drop format 

For multiple drop:

  * numberofobjects returns the number of multiple objects being dropped 

  * index returns the numeric index, starting with 1, of the object being dropped 

## Widget

[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")

## Description

movefrom is fired after moveto. Both movefrom and moveto are only fired if the drag source and drop target are in different widgets, otherwise movewithin is used.