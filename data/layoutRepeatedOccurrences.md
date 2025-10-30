[📋 Table of Contents](../toc.md)

---

# Layout of Repeated Occurrences

Components often present repeated occurrences of entities. Each component entity in a form or report component has an occurrence handle that is displayed when the entity is selected. 

You can create repetitions, either vertically or horizontally, by dragging its occurrence handle. By default, every repetition has the same dimensions and contains the same fields as the first painted entity. If a parent entity is repeated, its child entities are also repeated.

Figure 1. Repeating Occurrences (Default Entity Widget)  
![Form with repeating occurrences of default entity widget.](../images/RepeatingOccs.png)

At run time, Uniface displays multiple occurrences only if they exist; empty fields in unpopulated occurrences are not displayed, unless a new occurrence is added or inserted. 

Every component entity and field has a position expressed in terms of an x and y axis on the component canvas, expressed in characters. Fields in repeated occurrences have an offset instead of an absolute position. This offset specifies the distance between one repetition and the next. By default, offsets are bound to the width and height of component entities, meaning that the value of the offset matches the width or height of the entity.

## Repeated Occurrences in Forms

In form components, it is possible to disassociate the field offset from the entity offset at runtime using $paintedfieldproperties. This makes it possible for repeating occurrences to be occupy less area than the first occurrence, or even to have fields overlay each other.

**Related Information**  

[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.")