[📋 Table of Contents](../toc.md)

---

# Component Fields

A component field is a data container that can be represented in many different ways. If a field in a component exists in a application model, it inherits the properties that were defined for it in the application model.

You can represent any field as a widget, whether it is in the database or not.

A field's widget type determines how the field is represented on the client/server component at run time, and controls how users can use the data in that field. Widgets are classified according to their functionality, and whether they are standard (as supplied with Uniface), customized (modified standard widgets) or custom (built independently). 

Each widget contains properties that are specific both to its type and to the project GUI. You can change the widget type of a field. For example, you can change an edit box into a spin button.

Uniface interacts with the fields represented by widgets, but does not access widgets directly. For form and report components, it uses the Open Widget Interface (OWI) to access the widgets themselves, and to implement standard widgets.

In web applications, widgets used in static server pages are HTML controls; widgets in dynamic server pages are JavaScript-based.