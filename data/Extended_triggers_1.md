[📋 Table of Contents](../toc.md)

---

# Extended Triggers

Extended triggers are Proc modules that are executed in response to calls from a widget when a GUI event takes place. They are available for the drag-and-drop, form container, grid, map, tabex, tree, and OCX container widgets, and for some DSP widgets.

For example, the tree widget can call the expand trigger when the user clicks on a + symbol in the tree or otherwise expands a node. 

Extended triggers are defined using the trigger statement. They are similar to operations, but they cannot be called from Proc. An extended trigger can have parameters, usually only input parameters. 

Most widgets do not have extended triggers. The set of extended triggers available to widgets is different per widget type. If a widget has extended triggers, the default Proc code does nothing, but contains placeholders in which you can enter Proc code. 

**Related Information**  

Triggers: Extended

Extended Triggers for OCX Container Widgets