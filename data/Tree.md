[📋 Table of Contents](../toc.md)

---

# Tree

A hierarchical representation of data used for navigating through structured data. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Tree   
Physical Widget Default Definition:  |  utree  
Standard Triggers: |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.") activated when the user opens a tree item. Value Changedactivated when the user selects an item in the tree.  If the user opens a tree item using Expand (+), only the Detail trigger is activated. If the user opens an item with double-click, the item is open and selected, and both the Value Changed and Detail triggers are activated.   
Extended Triggers: | 

  * [close](close_1.md "The extended trigger close is fired when a tree node is closed, so that its subordinate tree items will no longer be shown in the list view.")
  * [collapse](collapse.md "The extended trigger collapse is fired when a tree item is collapsed, so that its subordinate tree items are no longer shown in the treeview.")
  * [columnsorted](columnsorted.md "The extended trigger columnSorted is fired when the user clicks a column header in the list view, thereby sorting the list view according to that column, in ascending or descending order.")
  * [columnwidth](columnwidth.md "The extended trigger columnWidth is fired when the user clicks and drags the header separator of the tree widget to a new location and drops it. This trigger is fired only in the list view and only when the user releases the dragged header separator.")
  * [copyto](copyto.md "The extended trigger copyto is fired when a drop with drop action Copy occurs.")
  * [createshortcutto](createshortcutto.md "The extended trigger createshortcutto is fired when a drop with drop action Create Shortcut occurs.")
  * [doubleclick](doubleclick.md "The extended trigger doubleclick is fired when the user double-clicks a tree or list item.")
  * [expand](expand.md "The extended trigger expand is fired when a tree item is expanded, so that its subordinate tree items are shown in the tree view.")
  * [moveto](moveto.md "The extended trigger moveto is fired on the drag source when a drop with drop action Move occurs.")
  * [movefrom](movefrom.md "The extended trigger movefrom is fired on the drag source when a drop with drop action Move occurs.")
  * [movewithin](movewithin.md "The extended trigger moveWithin is fired on the drag source when a drop with drop action Move occurs, if the drag & drop occurs within the same widget.")
  * [open](open_1.md "The extended trigger open is fired when a tree node is opened, so that its subordinate tree items are shown in the list view.")
  * [representationChanged](representationchanged.md "The extended trigger representationChanged is fired when the user ends an inline edit action by pressing Enter or Esc.")
  * [representationChanging](representationChanging.md "The extended trigger representationChanging is fired when the user starts to edit a node or leaf in the tree widget.")

Supported in Grid? |  No  
  
## Description

The tree widget displays data in a hierarchical structure. It can contain the following view modes:

  * Tree view shows the complete hierarchical structure, with the relationship between the objects in the data set. It displays both node and leaf items. 

  * List viewshows the contents of a single node in the structure. It can show details that cannot be displayed in the tree view. The list view also supports multiple select functionality (if Multiselect= true). 

  * Tree and list viewshows both the tree and list view, showing both the structure and item details in one overview. However, leaves are no longer displayed in the tree structure. If both views are enabled, the widget contains a split bar that splits the widget into these two views. The left pane contains the hierarchical tree structure, the right contains the contents of the selected tree item. 

Each item in a tree can have the role of either a node or a leaf. A node can contain child nodes and leaves. A leaf is the end of the tree hierarchy and cannot contain nodes or leaves. To define these roles, the icons that reflect their state (such as closed or open), use the Type property.

The content and structure of the tree widget are determined by the ValRep of the field associated with the widget. Tree widgets are normally used to display nested ValRep lists. The physical appearance of the tree data (state icons for nodes and leaves, text, labels, and so on) is determined by the properties of the widget. Set the tree widget properties in the component editor to define the basic tree definitions, such as the tree item types, initial tree structure, initial tree view, and the columns displayed in the list view. Use Proc to change and update the ValRep list and widget properties.

## Defining and Updating Tree Widget ValReps

At run time, you can refer to the tree widget definitions in Proc (using $valrep, $fieldvalrep, $properties, and $fieldproperties) to build or change the tree dynamically. 

To partially update a tree's ValRep (which is better than rebuilding the complete list), you can use $fieldvalrep. When used in tree widgets, $fieldvalrep provides extended functionality for manipulating the contents of ValRep list, enabling you to reorder, update, or delete the contents of the tree widget.

For more information on building and updating the contents of tree widget fields in Proc, see [Defining and Updating ValRep Lists for the Tree Widget](Define_the_ValRep_list_for_the_tree_widget.md "The items listed in a tree widget typically represent a nested ValRep list. You can populate the initial list when defining the widget properties in the component editor. To make changes to the list, you must use Proc to update or rebuild the list.") and [Dynamically Building the Tree Structure](Dynamically_building_the_tree_structure.md "The initial tree structure that you define can be overridden at run time by data stored in the application model. You can activate operations in services to retrieve the relevant data and build the ValRep list dynamically.").

## Drag and Drop Behavior

A tree widget is usually a representation of a data structure that is stored somewhere else, possibly in an entity on the same form. The extended triggers invoked by drag and drop actions can modify this data structure (removing, modifying, or adding occurrences) and then generate a new ValRep for the tree widget. 

All extended triggers for drag and drop are relevant in the tree widget, although MoveWithin is especially important. It is probably easier to use drag and drop behavior with a parent-child tree than with a level tree, because in the latter, MoveWithin would mean that the parent field of the moved child would have to updated. 

It is possible to drag multiple objects only from the list view part of a tree widget, and only if multiple-select is enabled in the list view.

The selected objects may have different formats. When they are dragged over the target, Uniface determines which format to use, and the appropriate cursor. 

  * If one or more objects cannot be dropped because no valid format is found, a no drop cursor is shown. 

  * If all objects can be dropped in the same format, the cursor glyph for that format is shown. 

  * If all objects can be dropped, but not all with the same format, the cursor glyph for the format U_MULTIPLESELECT is shown. 

When a drop action takes place, the relevant extended triggers are fired, once for each selected object. If the Proc in an extended trigger returns -1, the associated object is not dropped. If Proc returns -2, dropping of all objects is aborted. 

## Tree Navigation

When scrolling through the tree view using the navigation keys (Up and Down arrows), the Value Changed trigger is fired with a delay of about 1 second. This ensures that the List view is updated only when the cursor remains on an item for about a second, instead of being updated each time (and thereby slowing navigation). This behavior is much the save as the Windows Explorer.

## Limits

Table 1. Limits in List View Element |  Maximum Number  
---|---  
Columns |  128   
Characters per column |  9999   
Characters in column labels (LABELS element of $fieldproperties and $properties)  |  8192  
  
## Widget Properties

Table 2. Tree Widget Properties Property  |  Physical Name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes   
[Allow Sorting](SORTHEADER_AllowSorting.md "Indicates whether sorting is allowed for the data columns in List View.") |  SortHeader |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Auto Expand](AutoExpand.md "Automatically expand the top level contents of a tree widget when it is first opened.") |  AutoExpand |   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Build Tree Structure By](ITEMLEVEL_BuildTreeStructureBy.md "Specify how the initial tree structure is built.") |  ItemValue |  No   
[Collapse/Expand Buttons](HASBUTTONS_CollapseExpandButtons.md "Specify whether Expand \(+\) or Collapse \(-\) buttons are displayed in the Tree View.") |  HasButtons |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes   
[Inline Edit](INLINEEDIT_InlineEdit.md "Indicates whether the text of the nodes and leafs in the tree widget can be edited at run time.") |  InLineEdit |  Yes   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
Tree View and List View  
[List Only](ListOnly.md "Indicates whether a list view is displayed in the tree widget.") |  ListOnly |  No   
[MultiSelect](ListMultiSelect.md "Allows multiple selection in the list view of the tree widget") |  ListMultiSelect |  Yes  
[Node Lines](HASLINES_NodeLines.md "Indicates whether lines are displayed between node and nodes, and node and leaves in the Tree View.") |  HasLines |  Yes   
[Role](NODE_Role.md "Determines the behavior of tree items.") |  Node |  Yes  
[Root Lines](HASROOTLINES_RootLines.md "Indicates whether lines are displayed between first level or root tree items in the Tree View.") |  HasRootLines |  Yes   
[Separation String](SEPARATOR_SeparationStringr.md "String that separates selected tree items in the widget's field value when printing.") |  Separator |  Yes   
[Show Header](HEADER_ShowHeader.md "Specify whether the header should be displayed at the top of the List View:") |  Header |  Yes  Disabled if ListView is not R.   
[List View Style](LISTVIEW_ListView.md "Format of data is displayed in the List View.") |  ListView |  Yes, unless initially disabled.   
Type |  Type |  Yes   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
[Width of Tree](SPLITBARPOS_WidthOfTree.md "Width of the pane that displays the Tree View in relation to the List View, expressed as a percentage of the total width.") |  SplitBarPos |  No   
Column Properties for Detail List View |  |    
Label |  [Labels](Labels_1.md "Labels for columns that appear in the Details List View of the tree widget") |  Yes   
[Sorting](SORTVALUE_Sorting.md "Sort order used for data displayed the selected column at run time.") |  [Formats](FORMATS.md "Collection of properties defining the appearance of columns in the Details style of the list view of the tree widget.") |  Yes   
Alignment |  Yes   
Column Width |  Yes   
Drag-and-Drop Formats for Tree Item Types  
[Supported Drag Formats](DragFormat.md "Specifies the drag-and-drop formats that can be used to use when dragging objects in this widget.") |  DragFormat |  Yes  
[Accepted Drop Formats](DropFormat.md "Specifies the drag-and-drop formats that can be used to use when dropping objects in this widget") |  DropFormat |  Yes  
[Use Field Actions for All Drop Formats](DropActions.md "Specifies the text displayed in the pop-up menu for allowed actions when dropping objects in this widget.") |  DropAction |  Yes  
Properties set in the .ini file or in Proc  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [LSortChg](LSortChg_Sorting.md "Determines where the sort order of the list view can be changed.") |  Yes  
|  [LSortOrder](LSortOrder_SortingOrder.md "Defines the sort order the first time the column header is clicked.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
|  [selectiondelay](selectiondelay.md "Enables \(or disables\) a delay of 200 milliseconds before firing the Value Changed trigger in the Tree widget, when using keyboard navigation.") |  Yes  
  
**Proc**  

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

**Related Information**  

[Defining Tree Widgets](Define_a_tree_widget.md "A tree widget is useful for displaying and maintaining hierarchical information.")

[Drag and Drop Behavior](Drag_Drop.md "Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut.")

[Extended Triggers](Extended_triggers.md "Location for handling the processing of extended events generated by the grid widget, drag-and-drop, form container, map, tabex, tree, and OCX container widgets, and for some DSP widgets .")