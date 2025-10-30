[📋 Table of Contents](../toc.md)

---

# Defining Widgets in Forms and Reports

Use widgets in forms and reports to represent fields and to control how users can use the data in those fields. 

Most widgets are field-level widgets, rather than entity-level widgets. This means that you can represent any field as a widget, whether it is in the database or not. 

However, for widgets that display occurrences of entities, such as a scroll list in an Open dialog form, you must first build the list of values that the widget should contain before displaying their representations. Similarly, you cannot use a list box or drop-down list to show multiple occurrences of a foreign entity, without first retrieving and building the list, then assigning that list to a widget in a form. You can build and manipulate value-representation (ValRep) lists using Proc.

**Steps**  

[Painting Widgets](Paint_a_widget.md)

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

[Changing the Widget Type](Change_the_widget_type.md "Changing the widget type creates a \(local\) definition of a field that deviates from the application model default.")

[Defining Logical Widgets](Define_logical_widgets.md "A logical widget references a physical widget and optionally sets the values of some of its properties. Logical widgets are defined in the application .ini file.")

**Defining Specific Widgets**  

[Defining Command Buttons](usingCommandButtons.md "Command buttons enable the user to perform specific actions. They should only be used in form components, not in reports.")

[Defining Map Widgets](Define_a_map_widget.md "Use the map widget to define areas of an image that are potentially sensitive to mouse action.")

[Defining and Activating Tabs](Using_tab_wdigets.md "To use the tab widget, you need to create a main form that contains the tab widget, and one or more additional forms to contain the contents to be displayed in each tab page. You can then use Proc to activate the tab pages, set form focus, navigate between tabs, and control how tabs are closed. You can also dynamically control the appearance of the TabEx version of the tab widget")

[Defining Tree Widgets](Define_a_tree_widget.md "A tree widget is useful for displaying and maintaining hierarchical information.")

[Defining OCX Container Widgets](REQUIREMENTS_FOR_OCX.md)

**Related information**  

ValRep Lists for Widgets