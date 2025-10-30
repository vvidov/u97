[📋 Table of Contents](../toc.md)

---

# Painting Widgets

When painting widgets on components:

  * Avoid painting large numbers of widgets on a component. Too many widgets on a component can make the appearance very busy and confusing.

  * If you paint several hundred fields on a component, paint them as unifields, rather than widgets. Unifields do not require any Microsoft Windows resources.

  * If the end user might be running several Microsoft Windows applications at the same time, or running multiple virtual versions of Uniface under Uniface JTi, limit the number of widgets per component to approximately 100.

![Note icon](../images/note_icon.gif)Note:  All widgets used in Microsoft Windows applications are administered by the operating system via window handles, which are used for all widgets, cursors, fonts, and so on. The maximum number of window handles is 16,364. When this limit is reached, you cannot paint more widgets, and there is no warning or error.

To paint a widget:

  1. In the layout editor click the Widget Menu button on the Tool Palette and select a widget type from the menu.

  2. Move the pointer to where you want to paint the widget and drag the pointer to define the shape and size you want. You can adjust the size of a widget after you have painted it.

You must paint fields completely inside the surrounding entity, header, trailer, or break frame. The layout editor does not allow you to paint overlapping fields within fields. 

![Note icon](../images/note_icon.gif)Note: You can override this behavior and adjust the runtime layout using the $paintedfieldproperties Proc function.

  3. Right-click and select Rename to rename the field to an existing field in the application model or to a non-modeled field. 

  4. Double-click the field to edit the field's initial value, syntax, layout, characteristics, or widget type. 

Click >> next to Widget Type to edit the properties of the widget type.

**Related Information**  

Setting Widget Properties

[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.")