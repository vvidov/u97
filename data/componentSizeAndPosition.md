[📋 Table of Contents](../toc.md)

---

# Component Size and Position

The Top and Left properties of a form determine the position of the component in relation to the application window, both in the Development Environment and at runtime. The Depth and Width properties only affect the size of the component canvas in the layout editor. These properties are not the same as the absolute position and size that you can set using $windowproperties at runtime. 

![Note icon](../images/note_icon.gif)Note:  To have Windows handle positioning, set both Top and Left to 0 for all forms. When multiple forms are displayed, Windows stacks them in an offset cascade, with each form displayed one position below and to the right of the previous form. If there are very many open forms the stack continues to the bottom of the application window and begins again at top left position.

The Depth and Width properties have no influence at runtime. Instead, the size of the component is determined by the following factors, in order of priority: 

  * Parameters supplied with the run statement used to process the form. 

  * Size needed to show all entities and fields drawn on the component. 

  * Size of the application window. When required, Uniface resizes the form at run time. If the form is bigger than the application window, it is truncated and scroll bars appear on the form. 

These properties are not the same as the absolute position and size that you can set using $windowproperties at run time because: 

  * The form dimensions in these properties are expressed in columns and rows, whereas $windowproperties is expressed in pixels. 

  * The form size property does not take into account the size of panel and/or menus, whereas $windowproperties does.

If  View  ► Lock Form Position  is selected, you cannot change the values of any of these properties. 

**Related Information**  

[$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")