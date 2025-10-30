[📋 Table of Contents](../toc.md)

---

# Widget Properties

Each widget has its own set of properties that affect how the data is visually presented in the user interface. Widget properties can be set declaratively in component definitions, and at runtime using Proc.

The effect of widget properties depends on the user interface technology, the parent object, and the property itself. For example, if no background color is defined for a field-level widget, it may inherit the color from a parent occurrence, entity, or component. 

You can set widget property values in a variety of ways:

  * Set the default property values for widgets in the application initialization file. 

  * Set the properties of individual widgets in the application model or the component. These values are used when the component is instantiated at runtime, and they override the default property values.

  * Set or change values at runtime using Proc (or JavaScript for Dynamic Server Pages). Values set at runtime override property values that are set declaratively or by default.

For more information, see [Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.").

Widget properties may be static or dynamic. The values of static properties cannot be changed after the component has been instantiated. The values of dynamic properties can be changed after instantiation using Proc or JavaScript. 

At runtime, Uniface uses the default property values, declarative property values, and values set by Proc or JavaScript to determine the actual property values used.

## Property Names

Each property has a literal (or physical) name that is used when setting or changing its value in script or initialization files. However, because these names may be somewhat cryptic, more meaningful names are displayed in the Property Inspector (and are used in the documentation). For example the literal property clientsyntaxcheck is represented by Syntax Check in Browser. 

Property names are not case-sensitive, so Uniface interprets both clientsyntaxcheck and ClientSyntaxCheck as the same property.

**Subtopics**

  * [Setting Widget Properties](settingWidgetProperties.md)  
Widget properties can be specified in the application .ini file, in the application model, in components (and their templates), and in Proc and JavaScript.

**Widget Reference**  

[Widgets: Dynamic Server Pages](dspWidgets_intro.md "Dynamic server page widgets determine the appearance and layout of fields and labels. Uniface provides a pre-defined set of logical widgets.")

Widgets: Forms and Reports

[Widgets: Static Server Pages](HTML_controls_IS.md "Widgets for static server pages \(USPs\) are HTML controls that determine how data is represented in the web page. Compared to the widgets available for forms and dynamic server pages, HTML controls are fewer in number and have a more limited set of properties.")

**Related Information**  

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

[Controlling the Appearance of an Application](ApplicationAppearance.md "For most users, the user experience is dominated by the user interface and the ease with which they can accomplish their tasks. The application appearance includes the colors, images, widgets, and fonts. The ease of use is determined by the application design as a whole, the controls, navigation, menus, toolbars, and messages, and the sequencing of forms and events.")

[Presentation Properties](representationProperties.md "Presentation properties affect the visual representation of the application and data. Each object that can be viewed in the user interface has a collection of presentation properties that can be used to control what it looks like, and some other aspects of its visual behavior. They include widget properties of fields, entities and occurrences \(where applicable\), window properties of form and startup shells, HTML style properties in web applications, as well as custom properties.")