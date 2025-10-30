[📋 Table of Contents](../toc.md)

---

# Setting Widget Properties

Widget properties can be specified in the application .ini file, in the application model, in components (and their templates), and in Proc and JavaScript.

  * To define default widget properties, edit the application's .ini file and modify the logical widgets and their properties in the appropriate section.

    * For Dynamic Server Page widgets, this is [webwidgets]
    * Forms and Reports: [widgets]

These values are used for all widgets of the same type if they are not otherwise specified. Setting widget properties declaratively or in script overwrites the default properties.

  * To set widget properties declaratively:

    1. When defining a field or entity, select the Widget Type and click the >> button to display the appropriate properties dialog (if available).

    2. In the Component Editor, select a field in the Structure window, and choose Go To ► Widget Properties.

Alternatively, right-click the field and choose Field ► Widget Properties.

  * To set widget properties in Proc, use the appropriate Proc functions.

For example to set the background color of all occurrences of FIELD1: 

$properties(FIELD1) = "backcolor=lightblue" 

Table 1. Proc for Widget Properties Widget |  Proc |  Purpose  
---|---|---  
Field  |  [$properties](properties.md "Return or set the current widget properties of a field.") |  Gets or sets the initial or default widget properties of a field.   
[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.") |  Gets or sets the widget properties of an instance of a specified field.   
[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.") |  Gets or sets the current position and size for a specific instance of a field widget.  
Entity  |  [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") |  Gets or sets the widget properties of an entity.   
[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.") |  Gets or sets the current presentation properties of a specific inner entity occurrence.  
Occurrence  |  [$occproperties](occproperties.md "Return or set the properties of an occurrence.") |  In a Dynamic Server Page only, gets or sets the style properties of an individual occurrence.  
  
The Proc functions return only properties that have been explicitly set, either by a previous Proc function, or declaratively in the Development Environment. 

If no properties are explicitly set (that is, if all properties are left empty, undetermined, or with the value Default), the default properties determine the behavior and appearance of the widget at runtime. In this case, the Proc functions for addressing these properties, return an empty string. 

  * To set dynamically set widget properties in a Dynamic Server Page, you can define a web trigger or web operation that makes use of the JavaScript API to manipulate properties. 

Define a weboperation or webtrigger, and in the javascript block obtain the object and use the appropriate members to set, get, and clear the object's properties.

Table 2. JavaScript API Functions for Widget Properties  Member |  Purpose   
---|---  
[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.") |  Restores the initial presentation properties of the Entity object.  
[clearProperty](jsUniface_clearProperty.md "Restores the initial value of the specified property.") |  Restores the initial value of the specified widget property.  
[getProperties](jsUniface_getProperties.md "Returns the properties of this Uniface data object.") |  Returns the properties of the Entity object  
[getProperty](jsUniface_getProperty.md "Returns the value of a property of this Uniface data object.") |  Returns the value of a property of the Entity object  
[setProperties](jsUniface_setProperties.md "Sets widget properties for a Uniface data object in JavaScript.") |  Sets one or more widget properties for the Entity object.   
[setProperty](jsUniface_setProperty.md "Sets the specified widget property to a given value.") |  Sets the specified widget property for the Entity object to a given value.  
  
![Tip icon](../images/tip_icon.jpg)Tip: In Dynamic Server Pages it is often preferable to change the values of widget properties using JavaScript rather than Proc. Many changes are cosmetic rather than data-related so there is no need to go back to the server to make the change. Since widgets are rendered in the client browser, using JavaScript reduces the network traffic between the web server and client browser.

For more information, see [Executing Logic in the Browser](ExecutingLogicInBrowser.md "Uniface provides extensive support for executing logic in the browser, making it possible to reduce unnecessary data exchange between the client and the server.") and [APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.").

**Related Information**  

Widget Properties