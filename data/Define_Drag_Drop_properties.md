[📋 Table of Contents](../toc.md)

---

# Defining Drag and Drop Behavior for Picture and Tree Widgets

Drag and drop properties are supported by picture widgets and items in the tree widget.

## Before You Begin

Before setting drag and drop properties, ensure that drag and drop formats are defined. See [Defining Drag and Drop Formats](Define_a_Drag_Drop_format.md "Drag and drop formats determine the default and allowed actions for dragging and dropping objects in tree and picture widgets, as well as the pop-up menu options for dragging and dropping. They are not required for drag-and-drop widgets."). 

To define drag and drop properties declaratively: 

  1. Draw a tree widget or picture widget in an entity on a form, right-click, and choose FieldWidget Properties. 

Alternatively, choose Go to ► Widget Properties. 

  2. For the tree widget, click Types, and select an item in the Name list for which you want to define drag and drop properties.

  3. Click Drag & Drop. 

The Define Drag and Drop Properties form for the selected item opens. 

  4. In the Library list, select a format and add it to the Supported Drag Formats. 

  5. In the Library list, select a format and add it to the Accepted Drop Formats. 

The sequence of accepted drop formats is important; you can change the sequence with up and down arrows.

  6. Optionally, select Use Field Actions for all Drop Formats. 

This enables you to set the actions that will be applicable for all items dropped on the current drop target. By default, the format of the selected item determines the drop actions.

  7. If you have checked the Use Field Actions for all Drop Formats, define the popup menu that is shown when the right mouse button is used to drag an item over a drop target:

     * Indicate the default action for the formatMove, Copy or Create Shortcut is the default drop action for this format. The default drop action is shown in bold, together with the other enabled actions, when the popup menu is shown. Extended triggers are called when an action is selected from the popup menu.

     * Indicate at least one drop actions to be enabled in the popup menu. You must check at least one. (Cancel is always enabled. )

     * Optionally, redefine the texts for the actions in the popup menu.

## What to Do Next

you can also define drag and drop properties dynamically using $properties to define the widget properties Supported Drag Formats, Accepted Drop Formats, and Use Field Actions for All Drop Formats.

For example:

    $properties(FIELD1) = "DRAGFORMAT=QUEEN;DROPFORMAT=Triangle;DROPACTIONS=1!;Move!;Copy!;!;Cancel"

**Related Information**  

Picture

Tree