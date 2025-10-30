[📋 Table of Contents](../toc.md)

---

#  Format

Determines whether to copy only the binding information of the Uniface object, or the complete HTML.

For both options, the binding information will depend on whether the component is a static or a dynamic server page, and on the type of object itself.

## Options

  * Layout as HTML Formatgenerates the complete HTML for the object (or objects). For example: 

DSP: <input type="text" id="ufld:ORDER_ID.ORDER.SALES" value="Editbox"/>

USP: <x-subst type="text" name="ORDER_ID.ORDER.SALES" SYNC="1"> <input type="text" name="ORDER_ID.ORDER.SALES" value="Input"/> </x-subst>

This option is especially useful when you are first generating the Web layout, or need to add another element from the component structure.

  * Binding Information in Plain Textgenerates only the binding information. For example:

DSP: id=ufld:ORDER_ID.ORDER.SALES

USP: name=ORDER_ID.ORDER.SALES

This option is useful if you are working with an existing layout or externally maintained layouts, and need to bind an existing layout object to Uniface, or to change an existing binding.

**Related Information**  

[Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md "Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.")