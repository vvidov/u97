[📋 Table of Contents](../toc.md)

---

# Presentation Properties

Presentation properties affect the visual representation of the application and data. Each object that can be viewed in the user interface has a collection of presentation properties that can be used to control what it looks like, and some other aspects of its visual behavior. They include widget properties of fields, entities and occurrences (where applicable), window properties of form and startup shells, HTML style properties in web applications, as well as custom properties.

The effect of these properties depends on the user interface technology (web, Windows, character-based), the component type, the parent object, and the property itself. For example: 

  * In applications that run on Windows, window properties enable you to the appearance of component and startup shell windows. 

  * In web applications, window properties are not required, but properties that can be influenced by CSS are needed. Dynamic server pages provide built-in support for changing these properties dynamically, whereas static server pages do not.

  * Properties may be inherited from their parent object. For example, if no background color is defined for a field-level widget, it may inherit the color from a parent occurrence, entity, or component. 

## Property Overrides

Representation properties for an object may be set in initialization files, in declarative property definitions, and in Proc (and JavaScript for dynamic server pages). To determine the actual property value used, Uniface is guided by the following rules of precedence:

  1. Value set dynamically in Proc or JavaScript, for properties that support this. 

  2. Initial value set in Proc when the component is instantiated but before it is actually displayed.

  3. Initial value set declaratively in the Development Environment.

  4. If the property can be inherited from a parent object, the value defined for its parent.

  5. Application default value set in the initialization file. 

  6. Default value determined by the technology platform. 

Thus, a value set declaratively overrides the default value set in the initialization file, and a value set in Proc overrides the declarative value.

## Setting Properties in Proc

Uniface provides Proc functions that enable you to get and set representation properties. You can also define and set custom properties that you use for your own purposes.

![Note icon](../images/note_icon.gif)Note: The Proc functions only return properties that have been explicitly set, either by a previous Proc function, or declaratively in the Development Environment. If only default values are being used, the Proc functions return an empty string. 

Table 1. Proc for Presentation Properties Object |  Proc |  Description  
---|---|---  
Startup shell |  [$applproperties](applproperties.md "Set the representation properties of the startup shell.") |  Get or set the dynamic properties of the startup shell. These properties control the background color and background image of the startup shell on Windows.   
Form |  [$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.") |  Get or set the current window properties of a form.  
Entity |  [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") |  Get or set the initial or default widget properties of an entity.   
[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.") |  Get or set the current representation properties of a specific inner entity occurrence.  
Occurrence |  [$occproperties](occproperties.md "Return or set the properties of an occurrence.") |  Gets and sets the widget properties of an occurrence in a dynamic server page.  
Field (Widget) |  [$properties](properties.md "Return or set the current widget properties of a field.") |  Get or set the initial or default widget properties of a field.   
[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.") |  Get or set the widget properties of an instance of a specified field.   
[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.") |  Get or set the current position and size for a specific instance of a field widget in a form component.  
Label |  [$labelproperties](labelproperties.md "Get and set the text of an attached label.") |  Get or set the text of an attached label in a form component.   
  
##  Default Property Values

The default values of representation properties are determined by the user interface technology and the properties defined in the system initialization file. The default values of field-level widgets and Windows-specific objects can be set in the application initialization (.ini) file. 

The appearance of menus and panels in form components is also configurable. In the application initialization file, you can define default colors (or images), as well as colors to use for when highlighting menu items or panel buttons. 

Table 2. Initialization Settings to Define Presentation Property Defaults UI Platform |  Object |  Initialization Setting  
---|---|---  
Windows |  Startup Shell |  Shell  
Form (and Form template) |  Window  
Menus |  [Menu](menu_ini.md "Set the font, color, and image properties for menus.")  
Panels |  [Panel](Panel_ini.md "Set the color and border properties for all panels and toolbars in the application.") and [ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")  
Entity (default widget for Forms) |  [DefEntity](DEFENTITY.md "Sets the widget properties of the default entity widget in Form and Report components. Windows only.")  
Entity (Grid widget) |  Egrid in [widgets] section  
Named entities |  EntityName in [[entities]](_entities__009CB4B5DE7A47129E50771977D9403A.html "The \[entities\] section is used to set widget properties for the default entity widget used to represent entities in form components on Windows. It is possible to set the widget properties for the widget, for specific entities, for all entities with the same name, or for an entity in a specific form component.")  
Named area frames |  AreaFrameName in [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.")  
Fields, Widgets, Labels |  Logical widget name in [[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..") section  
Web |  Fields in DSP Widgets |  Logical widget name in [[webwidgets]](_WEBWIDGETS__F845399B89A7EE3FCB86B835EFE182D6.html "The \[webwidgets\] section is used to map logical and physical web widgets for DSPs.") section  
  
For example:

     [widgets]
    EditBox=ueditbox(font=editfont;autoselect=on;dimmedbackcolor=off)
    CommandButton=ucmdbutton(tooltip=on;font=buttonfont;actoneachclick=on)
    DropDownList=udropdownlist(font=listfont;forcefit=on;dimmedbackcolor=off)
    Combobox=ucombobox(font=listfont;dimmedbackcolor=off)
    CheckBox=ucheckbox(font=label;fittotext=off)
    ...

**Related Information**  

Widget Properties

[Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.")

[Entity and Occurrence Properties in Dynamic Server Pages](dsp_DefEntity.md "In Dynamic Server Page components, you can manipulate the widget properties of entities and occurrences in the runtime component using Proc or JavaScript. It is not possible to set these properties declaratively.")

Setting Widget Properties

[[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")

[[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..")