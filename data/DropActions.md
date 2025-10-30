[📋 Table of Contents](../toc.md)

---

# Use Field Actions for All Drop Formats

Specifies the text displayed in the pop-up menu for allowed actions when dropping objects in this widget.

Attribute | Value  
---|---  
Physical Property Name| DropActions  
Property Type| string  
Dynamic?| Yes  
Default value|   
  
## Description

Each drop format selected for use with the widget has a set of allowed actions. If you do not set this property, the defaults defined for the drag-and-drop format are used. 

Specifying this property enables you to customize the drag and drop behavior for this widget. Use this property to specify which of the actions are enabled for this widget, the default action, and the text to be displayed in the menu. 

When defining the property in Proc, specify a GOLD ; separated list.

## Syntax

"DefaultActionIndex!; MoveString!; CopyString!; CreateShortcutString!; CancelString"

## Values

  * DefaultActionIndexspecifies the Default Action

  * MoveStringtext to use in the pop-up menu for the Move action

  * CopyStringtext to use in the pop-up menu for the Copy action

  * CreateShortcutStringtext to use in the pop-up menu for the Create Shortcut action

  * CancelStringtext to use in the pop-up menu for the Cancel action

If action string is empty, the action is not allowed for this widget.

## Tree Widget

In a tree widget, the drag-and-drop properties are associated with tree item types. The property name incorporates the index number of the defined tree item types. Thus DropActions1 defines the actions for the first defined tree item type. 

## Applies To

  * Picture

  * Tree

For example, the following string means the default action is Move and the Create shortcut action is disabled.: 

    DropActions = "1!;Move!;Copy!;!;Cancel"

**Related Information**  

Drag and Drop Formats

[Defining Drag and Drop Formats](Define_a_Drag_Drop_format.md "Drag and drop formats determine the default and allowed actions for dragging and dropping objects in tree and picture widgets, as well as the pop-up menu options for dragging and dropping. They are not required for drag-and-drop widgets.")

[Drag and Drop Behavior](Drag_Drop.md "Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut.")