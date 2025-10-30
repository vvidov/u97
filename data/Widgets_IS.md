[📋 Table of Contents](../toc.md)

---

# Logical and Physical Widgets

Most Uniface widgets are logical widgets that are mapped to a physical implementation. A logical widget is a defined alias for a physical widget that optionally sets some of the physical widget's properties. Each physical widget can have one or more logical widgets that are derived from it.

Logical widgets are defined in the usys.ini file. For dynamic server pages, they are defined in the [webwidgets] section. For forms and reports, they are defined in the [widgets] section. Logical widgets for forms and reports are defined in the [widgets] section. Widgets for static server pages are Uniface-specific XHTML controls and have no logical representation.

![Tip icon](../images/tip_icon.jpg)Tip: The order in which widgets are listed in these sections is the order in which they are displayed in the Development Environment, so you can arrange them in your own preferred order. 

For example, the logical widget for an EditBox in a form component is mapped to the ueditbox physical widget, and sets some of its supported properties:

     EditBox=ueditbox(font=editfont;autoselect=on;dimmedbackcolor=off)

Logical widgets make it possible to:

  * Change or add default widget property values. 

For example, if you want to change the default font used in the Output Box widget, you can change the font property:
        
        ; OutputBox=uoutputbox(font=monosmall) ; standard definition
        OutputBox=uoutputbox(font=monomedium)  ; 

  * Completely change a widget implementation by changing the mapping. 

For example, the TabEx widget provides more functionality than the Tab widget. You can direct the Tab logical widget to the utabex physical widget to take advantage of this functionality without changing the widget type in existing component definitions:
        
        ;Tab=utab    ; standard Uniface mapping
        Tab=utabex   ; custom mapping to the utabex widget
        TabEx=utabex

  * Define custom logical widgets by declaring a name, mapping it to a physical widget, and setting the properties as desired. 

For example, you could define your own edit box as follows:
        
        BlueEditBox=ueditbox(font=editfont;autoselect=off;backcolor=steelblue)

## Logical Widget Names

If you define your own logical widgets, follow these guidelines:

  * Maximum length: 16 characters 

  * Valid characters: A-Z, 0-9

  * First character must be a letter (A-Z) 

  * Uniface reserved words are not allowed 

  * Do not use widget names that begin with IDF. These are reserved for internal use. 

  * Do not use a name that is the same as a physical widgets (and do not add a custom physical widget using the same name as any existing logical widget) 

  * Avoid names starting with the letter U to prevent conflicts with Uniface objects 

**Subtopics**

  * [Defining Logical Widgets](Define_logical_widgets.md)  
A logical widget references a physical widget and optionally sets the values of some of its properties. Logical widgets are defined in the application .ini file.

**Related Information**  

Widget Properties

[Defining Logical Widgets](Define_logical_widgets.md "A logical widget references a physical widget and optionally sets the values of some of its properties. Logical widgets are defined in the application .ini file.")