[📋 Table of Contents](../toc.md)

---

# copyto

The extended trigger copyto is fired when a drop with drop action Copy occurs. 

    trigger copyTo
    params
       string dragvalue : in
       string dropformat : in
       string itemvalue : in
       numeric numberofobjects : in
       numeric index : in
    endparams
    
    end ; trigger copyTo

## Parameters

  * dragvalue returns the value of the dragged object 

  * dropformat returns the negotiated drop format 

  * itemvalue returns the value of the (tree) item on which the drop occurs; this value will be "" (empty string) if a drop occurs on a widget, for example, on a picture widget. 

For multiple drop:

  * numberofobjects returns the number of multiple objects being dropped 

  * index returns the numeric index, starting with 1, of the object being dropped 

## Widget

Drag-and-Drop