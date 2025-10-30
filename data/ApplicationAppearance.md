[📋 Table of Contents](../toc.md)

---

# Controlling the Appearance of an Application

For most users, the user experience is dominated by the user interface and the ease with which they can accomplish their tasks. The application appearance includes the colors, images, widgets, and fonts. The ease of use is determined by the application design as a whole, the controls, navigation, menus, toolbars, and messages, and the sequencing of forms and events.

The look and feel of a Uniface application is determined by the following:

  * Platform and operating system of the application. For desktop applications, the operating system is Microsoft Windows, but the specific version of Windows will affect the appearance. The OS and web browser can affect the appearance of web applications.

  * Component type. For example, dynamic server pages provide much more control over application appearance than static server pages. 

  * Component layout, including component and field size, choice of widgets, alignment and spacing, and so on. This can be set in the Development Environment or controlled at runtime using Proc. 

  * Representation properties. Default values for widget properties may be specified in the initialization (usys.ini) file, but the defaults can be overridden by values set in the application model, component definition, or in Proc.

**Subtopics**

  * Widgets  
A widget is the user interface control of an object in a presentation component. It can display data values, control how values are modified, and it determines the object's appearance. 
  * Presentation Properties  
Presentation properties affect the visual representation of the application and data. Each object that can be viewed in the user interface has a collection of presentation properties that can be used to control what it looks like, and some other aspects of its visual behavior. They include widget properties of fields, entities and occurrences (where applicable), window properties of form and startup shells, HTML style properties in web applications, as well as custom properties.
  * Entity Widget Properties  
In Form and Dynamic Server Page components, you can manipulate the appearance of an entity or occurrence by setting its representation properties, even if there is no entity widget explicitly available. 
  * Menus and Toolbars  
Menus and toolbars are organized groups of items that enable users to see and execute application commands. 
  * Color Handling  
The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value (expressed as decimal or hexidecimal values). 
  * Image Handling  
Uniface can display and print pictures that are stored as image files on disk, as glyphs, or BLOBs in a database. The type of picture can affect performance.

**Related Information**  

Component Layout

Changing Form Layout Dynamically

Widgets: Forms and Reports