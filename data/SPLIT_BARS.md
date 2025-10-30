[📋 Table of Contents](../toc.md)

---

# Split Bars

A split bar divides a form or widget horizontally or vertically, making it possible to resize the resulting panes by dragging the split bar.

The panes of a split form or widget can become larger or smaller in proportion with changes to the size of the canvas. You can resize the complete canvas by resizing the frame window. Positioning the mouse cursor over a split bar changes it to a double arrow that you can then drag to change the size. 

![Tip icon](../images/tip_icon.jpg)Tip: Split bars are particularly useful in tree widgets, where they can be used to resize tree and list view panes, and with grid widgets where they can be used to manage the layout of the fixed areas of the form.

## Restrictions

The following restrictions apply when using split bars:

  * Not available for Unifields. 

  * Scroll bars do not appear in panes that are formed by split bars.

  * A contained form with split bars should have a layout that fits the widget, otherwise the runtime form instance may be larger than the limits defined by the split bars. For example, don't make the contained form fit in a portrait Tab widget and later use it in a landscape Form Container. 

  * If you insert a split bar in an entity, and subsequently paint multiple occurrences of that entity, the duplicate entities can contain split fields. The duplicate split bars can hide some parts of the duplicate fields.

## Storing Layout State

At run time, Uniface saves the state of the form, including the split bar positions, in the Registry. It is also possible to lock split bars so that users do not have the ability to move them. (This behavior can be changed using the [Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.") and [Layout State Storage](LayoutStorage.md "Determines how the layout state for forms and grid widgets is stored. Valid values are PROCESS, COMPONENT, or INSTANCE.") window properties and the [History](HISTORY.md "Specifies whether form layout information is stored in the Registry.") initialization setting.) 

Uniface does not store the layout of split bars when: 

  * They are placed on a contained form (used in a Tab, TabEx, or Form Container widget). 

  * A component is run in test mode in the Development Environment or using /tst.

**Subtopics**

  * [Defining Split Bars](definingSplitBars.md)  

**Related Information**  

[Defining Split Bars](definingSplitBars.md)

Using the Grid Widget