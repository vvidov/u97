[📋 Table of Contents](../toc.md)

---

# ValRep Lists for Widgets

A ValRep list is an associative list of items, in which each item consists of a field value and its representation in the format of Value=Representation. A ValRep list allows you to store a short value for a field, while displaying a more meaningful representation. 

For example:EN=English; FR=French; DE=German

The representation in an associative list can be referenced by its associated value. The Representation property for drop-down list and list box widgets can include an icon preceding the text. For more information, see [Images in ValRep Lists](ValRep_syntax_2F7D8A4461AE5C1D553B560913497FD8.html#reference_2F7D8A4461AE5C1D553B560913497FD8__section_77751629EE0136BBE967BF123EB7C628).

Although it is possible for a Value part of up to 511 bytes to be stored, validation fails for values larger than 289 bytes. The Representation part can be any length.

The appearance of the list depends on the type of widget, and the properties for the field in which the list is displayed. ValRep lists make it possible to dynamically update displayed fields, and make data values more readable or localized for the end user. 

You can define ValRep lists for widgets such as list boxes, drop-down lists, radio groups, and tree widgets. Although you can define the initial ValRep list when you define the widget for a field, you can manipulate it dynamically using Proc, for example with $fieldvalrep or $valrep. 

ValRep lists are useful in restricting user input to valid values. Uniface uses the values defined in a ValRep list when performing syntax checks for fields at run time. A user cannot enter a value that does not match the value or range of values specified in the ValRep list.

![Note icon](../images/note_icon.gif)Note: If you have a ValRep list of more than 32768 items, you should set the [$NO_VALREP_CHECK](NO_VALREP_CHECK.md "Disable the validation of the contents of a field against the values in the ValRep list.") assignment setting to prevent this syntax check. A ValRep list of this size is not very practical for a user, and should be avoided.

ValRep lists can be set at runtime, so Uniface imposes declarative and procedural validation checks on the value selected from a ValRep list. 

## ValRep Lists for Tree Widgets

The tree widget uses ValRep lists to populate its tree structure. Tree widgets are typically very dynamic and commonly you need to update part of a the list. Special functionality is available for the $fieldvalrep function when used in a tree widget that enables you to update the ValRep list of a tree widget completely, partially, or to reorder the items in the list. For more information, see [Tree](Tree.md "A hierarchical representation of data used for navigating through structured data.") and [Defining and Updating ValRep Lists for the Tree Widget](Define_the_ValRep_list_for_the_tree_widget.md "The items listed in a tree widget typically represent a nested ValRep list. You can populate the initial list when defining the widget properties in the component editor. To make changes to the list, you must use Proc to update or rebuild the list.")..

**Subtopics**

  * ValRep List Syntax  
A ValRep list is an associative list that defines the allowed values of a field, and their representation in a widget. 

**Related Information**  

ValRep List Syntax

[Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure.")

[List Handling in Proc](listHandling.md "Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.")