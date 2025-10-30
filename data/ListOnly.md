[📋 Table of Contents](../toc.md)

---

# List Only

Indicates whether a list view is displayed in the tree widget. 

Attribute | Value  
---|---  
Physical Property Name| ListOnly  
Property Type| boolean  
Dynamic?| No  
Default value|    
  
## Description

When defining tree widget properties in the Define Tree Properties dialog box, you can check the Tree View and List View check boxes. This sets the ListOnly property as shown in the following table:

Table 1. Effect of Tree View and List View Tree View | List View | Effect  
---|---|---  
T | F | ListOnly = F  
T | T | ListOnly = F  
F | T | ListOnly = T  
  
The tree widget must have a view specified. If you do not specify a view, the Tree View is enabled. 

If both Tree View and List View are selected, the tree widget is displayed with two panes separated by a split bar. The left pane contains the hierarchical tree structure, the right contains the nodes and leaves of the selected tree item. The List View displays both nodes and leaves. Double-clicking a node displays its leaves. 

If you do not select the List View check box when defining the initial tree widget properties, you cannot dynamically show or hide the list box at run time.

![Note icon](../images/note_icon.gif)Note: The List View check box in the Define Tree Properties dialog box is not the same as the ListView property in Proc, which maps to List View Style.

## Applies To

Tree