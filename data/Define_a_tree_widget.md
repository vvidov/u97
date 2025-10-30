[📋 Table of Contents](../toc.md)

---

# Defining Tree Widgets

A tree widget is useful for displaying and maintaining hierarchical information. 

The following steps describe how to define a tree widget declaratively using the Define Tree Widget Properties dialogs. However, you can define more powerful and flexible functionality using Proc. 

To define a tree widget:

  1. Specify the initial view to be used. Select Tree View, List View, or both.

If you choose both views, the widget is split into two panes; the left for the tree view, and the right for the list view. If you choose only one of these views, one pane is displayed for that view.

  2. Specify the properties of the views you selected. 

  3. If you choose to use a List View, click Columns to define the labels and formatting for the Details view. 

You can dynamically modify the List View formatting using the Formats and Labels properties in Proc.

  4. Click Types to define the tree item Type. 

Tree item types define the roles and icons used for items in the tree. You cannot define the structure and contents of the tree widget until you do so.

  5. Optionally, define the drag and drop properties for the tree items before returning to the Define Tree Properties dialog box. 

For more information, see Defining Drag and Drop Behavior for Picture and Tree Widgets.

  6. Set the Build Tree Structure By property to determine whether the structure is by numbered level or by unique child-to-parent identifier.

  7. Click Structure to build the initial tree view structure. 

Add and organize tree items in the structure, using the arrow keys to move items in the hierarchy.

If you chose Level to build the tree, the identifier is determined by the level number and is incremented automatically as you add and move items. If you chose Child-Parent, enter a unique identifier in the Identifier field. 

For each item, select the Tree Item Type, which is derived from the Types property. 

![Note icon](../images/note_icon.gif)Note: The tree view structure can be changed at runtime by building a ValRep list in Proc. 

  8. Set the other properties as desired. 

**Subtopics**

  * Defining and Updating ValRep Lists for the Tree Widget  
The items listed in a tree widget typically represent a nested ValRep list. You can populate the initial list when defining the widget properties in the component editor. To make changes to the list, you must use Proc to update or rebuild the list.
  * Dynamically Building the Tree Structure  
The initial tree structure that you define can be overridden at run time by data stored in the application model. You can activate operations in services to retrieve the relevant data and build the ValRep list dynamically.

**Related Information**  

Tree