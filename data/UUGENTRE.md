[📋 Table of Contents](../toc.md)

---

# Define Tree Properties

Specify the structure and properties of a tree widget. 

Use this dialog box to define the initial tree structure. To populate the tree with data at run time, you must define a ValRep list in the Execute trigger of the form on which this widget is painted.

## Buttons

  * Columnsdefine the columns and properties in the list view

  * Typesdefine tree item types in the tree. 

  * Structuredefine the location of tree items in the tree hierarchy. Specify the Build Tree Structure By property first.

  * Morespecify additional properties for this widget. 

## Properties

  * [Tree View and List View](UUGENTREUCFIELDCHECKTREE.md "Indicate the views displayed in the tree widget.")

    * [Collapse/Expand Buttons](HASBUTTONS_CollapseExpandButtons.md "Specify whether Expand \(+\) or Collapse \(-\) buttons are displayed in the Tree View.")

    * [Auto Expand](AutoExpand.md "Automatically expand the top level contents of a tree widget when it is first opened.")

    * [Root Lines](HASROOTLINES_RootLines.md "Indicates whether lines are displayed between first level or root tree items in the Tree View.")

    * [Node Lines](HASLINES_NodeLines.md "Indicates whether lines are displayed between node and nodes, and node and leaves in the Tree View.")

    * [List View Style](LISTVIEW_ListView.md "Format of data is displayed in the List View.")

    * [Show Header](HEADER_ShowHeader.md "Specify whether the header should be displayed at the top of the List View:")

    * [Allow Sorting](SORTHEADER_AllowSorting.md "Indicates whether sorting is allowed for the data columns in List View.")

  * [Build Tree Structure By](ITEMLEVEL_BuildTreeStructureBy.md "Specify how the initial tree structure is built.")

    * [Width of Tree](SPLITBARPOS_WidthOfTree.md "Width of the pane that displays the Tree View in relation to the List View, expressed as a percentage of the total width.")

    * [Separation String](SEPARATOR_SeparationStringr.md "String that separates selected tree items in the widget's field value when printing.")

  * [Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.")

  * [3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.")

  * [Inline Edit](INLINEEDIT_InlineEdit.md "Indicates whether the text of the nodes and leafs in the tree widget can be edited at run time.")

  * [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")

  * [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")

  * [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")

  * [Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.")

  * [Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.")

## How to

  * [Defining Tree Widgets](Define_a_tree_widget.md "A tree widget is useful for displaying and maintaining hierarchical information.")

  * [Defining and Updating ValRep Lists for the Tree Widget](Define_the_ValRep_list_for_the_tree_widget.md "The items listed in a tree widget typically represent a nested ValRep list. You can populate the initial list when defining the widget properties in the component editor. To make changes to the list, you must use Proc to update or rebuild the list.")

  * [Dynamically Building the Tree Structure](Dynamically_building_the_tree_structure.md "The initial tree structure that you define can be overridden at run time by data stored in the application model. You can activate operations in services to retrieve the relevant data and build the ValRep list dynamically.")

**Related Information**  

[Tree](Tree.md "A hierarchical representation of data used for navigating through structured data.")