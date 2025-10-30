[📋 Table of Contents](../toc.md)

---

# Setting DSP Widget Properties

  * To set the default properties of DSP widgets, edit the widget mappings in the [webwidgets] section of usys.ini.

  * To set properties declaratively in the Development Environment.

    1. Double-click the field to display its properties dialog, then click the `[>>]` button next to the DSP Widget Type to display and edit the widget properties. 

The Widget Properties dialog lists _selected_ properties. 

    2. To set any CSS and HTML property supported by the corresponding HTML5 control, click the More button and add (or remove) CSS styles and HTML attributes.

To prevent conflicts with the names of Uniface properties, prefix the CSS style name with style:, for example style:color=red. Prefix HTML attributes with html:, for example, html:size=10. 

  * To set values of the widget properties in Proc, use the following commands: 

    * For fields: $properties and $fieldproperties
    * For entities: $entityproperties and $curentproperties
    * For occurrences: $occproperties
  * Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using JavaScript API functions, such as setProperty and getProperty. For more information, see [APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.").

![Tip icon](../images/tip_icon.jpg)Tip: In Dynamic Server Pages it is often preferable to change the values of widget properties using JavaScript rather than Proc.