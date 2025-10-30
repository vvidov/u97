[📋 Table of Contents](../toc.md)

---

# Dimension

Determines the size and location of the form window. 

Attribute | Value  
---|---  
Physical Property Name| DIMENSION  
Property Type| string  
Dynamic?| Y  
Default value|   
  
## Description

The DIMENSION property determines the size and location of the form window. The VertPos and HorizPos arguments are given in character cells from the upper left corner of the application window. 

![Note icon](../images/note_icon.gif)Note:  To have Windows handle positioning, set both VertPosand HorizPosto 0 for all forms. When multiple forms are displayed, Windows stacks them in an offset cascade, with each form displayed one position below and to the right of the previous form. If there are very many open forms the stack continues to the bottom of the application window and begins again at top left position.

The VertSize and HorizSize arguments determine the size of the form window (in character cells). 

For example, the following statement starts a display-only form instance that is 20 characters wide and 10 character cells high: 

    $1 = $1 + 1
    newinstance "MYFORM", "MYFORM%%$1", "DISPLAY=TRUE;DIMENSION=0,0,20,10"

For a form started with run, the first time it is loaded, the position and size arguments from the run statement determine the position and size of the form. If the form is run again, it is not reloaded. This means that, even if new position and size arguments are present, the values from the first invocation of the form are used. You can override this behavior by selecting the form property Drop Form from Memory. In this case, the form is not maintained on the form stack; the position and size arguments are reestablished each time the form is loaded. 

You can use the $windowproperties Proc function at run time to change the window position and size of a form instance.