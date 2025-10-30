[📋 Table of Contents](../toc.md)

---

# Value and Representation

Value and representation for each item in the widget. 

  * Valueactual value of the field (database or otherwise) when this item is selected. 

  * Representationlabel used to represent the item in the widget. For the drop-down list widget and list box widget, the Representation can also specify an icon. For more information, see [Images in ValRep Lists](ValRep_syntax_2F7D8A4461AE5C1D553B560913497FD8.html#reference_2F7D8A4461AE5C1D553B560913497FD8__section_77751629EE0136BBE967BF123EB7C628).

When the user selects multiple items in a widget, Uniface creates an indexed list of the corresponding values, with items separated by the subfield separator; the default is GOLD ; (semicolon). If multiple selection is allowed, the field should be defined with subfields. 

The list processing Proc instructions (for example, delitem, getlistitems, sort/list) can be used to manipulate the list of values and representations, for the $valrep of the field in this entity (globally) or for the $fieldvalrep of the field in this occurrence (locally). 

**Related Information**  

Value and Representation for Pictures