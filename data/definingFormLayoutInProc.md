[📋 Table of Contents](../toc.md)

---

# Changing Form Layout Dynamically

For form components, you can override the layout as defined in the Form Layout Editor using the $paintedfieldproperties Proc function. At runtime, the form displays the fields using the position and size coordinates and optional Z-order specified with this function. 

It is possible to move and resize fields in a form, with the following exceptions:

  * Labelsmoving the field does not move the label

  * GUI onlyit is not possible to alter the layout of fields in character-based forms

  * Grid widgetsfields in grid widgets cannot be moved or resized

$paintedfieldproperties returns or sets the _dynamic_ widget properties for the specified widget, independent of the retrieved occurrence. $paintedfieldproperties accepts the following properties related to position and size, expressed in characters: 

  * xpossets the horizontal position

  * ypossets the vertical position

  * xsizesets the horizontal size

  * ysizesets the vertical size in characters 

  * zorderplaces the painted field to top or bottom of a stack of fields, along a virtual Z-axis (Z-order). This is useful when fields stack or overlap.

You can define absolute values for theses properties, or you precede them by a + or - to set relative values, as shown in the following examples.

The following Proc moves the second repetition of field MYFIELD to position 20 horizontally and 15 vertically: 

    $paintedfieldproperties("MYFIELD","2","xpos;ypos") = "xpos=20;ypos=15"

The following Proc moves the second repetition of field MYFIELD 5 characters to the left and 6 characters down: 

    $paintedfieldproperties("MYFIELD","2","xpos;ypos") = "xpos=5;ypos+=6"

**Related Information**  

[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.")