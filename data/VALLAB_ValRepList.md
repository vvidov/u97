[📋 Table of Contents](../toc.md)

---

# ValRep List

GOLD-delimited string of value-representation pairs that define the values the widget can have (for example if it is a drop-down list or radio group). 

Attribute | Value  
---|---  
Physical Property Name| VALLAB  
Property Type| single-line string  
  
## Description

Click the >> button to define the list of value-representation pairs.

  * Valueactual value of the field (database or otherwise) used when this item is selected. 

  * Representationlabel that Uniface uses to represent the item in the widget. 

If the user selects multiple items in a widget, Uniface creates an indexed list of the corresponding values, with items separated by the subfield separator, by default, GOLD ; (semicolon). If multiple selection is allowed, the field should be defined with subfields. 

You can use list processing Proc instructions (for example, delitem, getlistitems, sort/list) to manipulate the list of values and representations, for the $valrep of the field in this entity (globally) or for the $fieldvalrep of the field in this occurrence (locally). 

**Related Information**  

ValRep Lists for Widgets

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[List Handling in Proc](listHandling.md "Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.")