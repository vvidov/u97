[📋 Table of Contents](../toc.md)

---

# Developing Desktop Applications

You can use Uniface to build desktop applications that run under Windows, or even as character-based applications.

**Subtopics**

  * How a Uniface Desktop Application Works  
A desktop application consists of a startup shell and one or more form components, and can also have service and report components that are usually run on a remote server.
  * Forms  
Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal (form retains focus until it is closed) or non-modal (users can switch focus to other forms). They can also be used for character-based applications.
  * Reports  
Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.
  * [Component Layout and Structure](componentLayoutAndStructure.md)  
For presentation components, the layout determines the data structure. Thus, related entities are nested within each other, and component fields can only be defined inside entities. For form components, it is possible to change the layout at runtime using Proc, for example repositioning fields to ignore entity boundaries. However, the layout in the development object always reflects the data structure. 
  * [Constructing Forms and Reports](definingFormsAndReports.md)  
Forms and resports are presentation components used in client/server applications.
  * Popup Forms  
Popup forms are displayed as secondary windows that are anchored to a field, although their position is completely configurable. They can be used in situations where you want to display or gather a limited amount of data, for example, in a ribbon bar or super tooltip.
  * Widgets for Forms and Reports  
The standard widgets for forms and reports are logical widgets that are supplied by Uniface. 
  * Labels  
Labels are development objects that contain text that appears on a presentation component. 
  * [Area Frames](areaAndLineFrames.md)  
Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component. 
  * Split Bars  
A split bar divides a form or widget horizontally or vertically, making it possible to resize the resulting panes by dragging the split bar.
  * Headers, Trailers, and Break Frames  
Report components (and form components intended for printing) can have headers and trailers that appear at the top and bottom of printed pages, and inline headers or page breaks. These are defined using header frames, trailer frames, and break frames.
  * Menu Objects  
Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access. 
  * Panels  
Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells. 
  * Language Setups  
A language setup defines a language-specific definition (known as a _variation_) for specific types of Uniface objects, such as date and time formats, editor messages, button texts, and so on. Language setups allow you to deploy a Uniface application in different languages. 
  * Drag and Drop Behavior  
Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut. 
  * Glyphs  
Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on. 
  * [Access Keys](ALT_keystroke_access_keys.md)  
An access key is a key or combination of keys that, when pressed, gives focus to or activates a field or widget. Access keys help users to navigate Uniface components. Labels and some widgets support access keys.
  * [Printing from Uniface](printing.md)  
Uniface supports printing from presentation components, which determine the content and layout of the data to be printed. 
  * Online Help for Uniface Applications  
Uniface enables you to retrieve and display help topics, either using the native help system or Uniface help texts.
  * Structure Editor  
The structure editor is the event handler for form components. It maintains the in-memory data structure that represents the data in the open forms. It does so by processing the event input queue, ensuring that required processing occurs in response to events in the queue.
  * Developing for Windows CE  
To build Uniface applications that can be installed and deployed on mobile devices that run Windows CE, such as Pocket PCs running Microsoft Windows Mobile 5, you can use Form components to provide the user interface.