[📋 Table of Contents](../toc.md)

---

# Triggers: Extended

Extended triggers are script modules that are executed in response to events associated with a widget. They can be fired as a result of user actions, such as clicking a widget, or they can be invoked by the callfieldtrigger Proc command.

Extended triggers are defined in the Extended Triggers trigger container. For widgets in forms and reports, you can define them using the trigger Proc statement.

For DSP widgets, they can be defined using the webtrigger Proc statement for client-side execution, or the trigger statement for server-side execution.

**Subtopics**

  * [close](close_1.md)  
The extended trigger close is fired when a tree node is closed, so that its subordinate tree items will no longer be shown in the list view. 
  * [collapse](collapse.md)  
The extended trigger collapse is fired when a tree item is collapsed, so that its subordinate tree items are no longer shown in the treeview. 
  * [Column_Resized](Column_Resized.md)  
The extended trigger Column_Resized is fired when the user resizes the column width with the mouse or when a column is made visible with the $columnsyntax. It is not fired when the size is changed with the columnwidth entity property. 
  * [ColumnHeader_LClicked](ColumnHeader_LClicked.md)  
The extended trigger ColumnHeader_LClicked is fired whenever the user left-clicks a column header of the grid widget.
  * [columnsorted](columnsorted.md)  
The extended trigger columnSorted is fired when the user clicks a column header in the list view, thereby sorting the list view according to that column, in ascending or descending order. 
  * [columnwidth](columnwidth.md)  
The extended trigger columnWidth is fired when the user clicks and drags the header separator of the tree widget to a new location and drops it. This trigger is fired only in the list view and only when the user releases the dragged header separator. 
  * [copyto](copyto.md)  
The extended trigger copyto is fired when a drop with drop action Copy occurs. 
  * [CornerButton_LClicked](CornerButton_LClicked.md)  
The CornerButton_LClicked trigger is activated when the user clicks the corner button of the grid widget., with or without any combination of the `[Shift]`, `[Alt]`, and `[Control]` keys. 
  * [createshortcutto](createshortcutto.md)  
The extended trigger createshortcutto is fired when a drop with drop action Create Shortcut occurs. 
  * [doubleclick](doubleclick.md)  
The extended trigger doubleclick is fired when the user double-clicks a tree or list item. 
  * [expand](expand.md)  
The extended trigger expand is fired when a tree item is expanded, so that its subordinate tree items are shown in the tree view. 
  * loadError  
Use this trigger to notify the user about an invalid URL or other error returned by the embedded browser in the HTML widget. 
  * movefrom  
The extended trigger movefrom is fired on the drag source when a drop with drop action Move occurs. 
  * moveto  
The extended trigger moveto is fired on the drag source when a drop with drop action Move occurs. 
  * movewithin  
The extended trigger moveWithin is fired on the drag source when a drop with drop action Move occurs, if the drag & drop occurs within the same widget. 
  * OnBlur  
The OnBlur web trigger is used to program behavior when the DSP widget loses focus. 
  * OnChange  
This trigger is used to program behavior when data in the DSP widget is changed in the browser. 
  * OnClick  
This trigger is used to program behavior when the user clicks on DSP widget. 
  * OnDblClick  
This trigger is used to program behavior when the user double-clicks the DSP widget. 
  * onTabButton  
The onTabButton extended trigger is used to implement the processing that should occur when a user clicks the tab button, if present, in the active tab of the TabEx widget. 
  * onEdit  
Extended trigger for handling changes to the content of an edit box as the user types, when the OnEdit widget property is True. The onEdit trigger is typically used to implement incremental search functionality, in which the retrieved results change as the user enters a search profile
  * OnEdit  
The OnEdit extended trigger is fired as soon as a field value is changed as a result of user interaction, such as entering a character, cutting or pasting text, or undo or redo of character entry. 
  * OnFocus  
The OnFocus web trigger is used to program behavior when the DSP widget gets focus. 
  * OnKeyPress  
This trigger is used to program behavior when the user presses a key while the widget has focus. 
  * OnSyntaxError  
The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.
  * OnSyntaxErrorResolved  
The OnSyntaxErrorResolved web trigger is used to customize behavior when a field syntax error has been corrected.
  * open  
The extended trigger open is fired when a tree node is opened, so that its subordinate tree items are shown in the list view. 
  * representationChanged  
The extended trigger representationChanged is fired when the user ends an inline edit action by pressing Enter or Esc.
  * representationChanging  
The extended trigger representationChanging is fired when the user starts to edit a node or leaf in the tree widget.
  * Resized  
The extended trigger Resized is fired when the parent form is started, and whenever the widget is resized (which is only possible if the Attach property is set). 
  * rollover  
The extended trigger rollover is fired when a user moves into a map polygon, if the Sense field has been set to rollover. When this happens, the rollover image demarcates the polygon. 
  * RowHeader_LClicked  
The extended trigger RowHeader_LClicked is fired whenever the user left-clicks a row header of the grid widget.
  * Viewport_Resized  
The extended trigger Viewport_Resized enables you to react to changes made when the form or grid widget is resized.

**Related Information**  

[Extended Triggers](Extended_triggers_1.md "Extended triggers are Proc modules that are executed in response to calls from a widget when a GUI event takes place. They are available for the drag-and-drop, form container, grid, map, tabex, tree, and OCX container widgets, and for some DSP widgets.")

[Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md "An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.")

[Drag and Drop Behavior](Drag_Drop.md "Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut.")