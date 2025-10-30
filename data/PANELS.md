[📋 Table of Contents](../toc.md)

---

# Panels

Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells. 

The appearance of a panel depends on GUI, and on how it is used by a form or startup shell: 

  * Form panelpanel assigned to a form. It is displayed whenever the form is displayed. You can define one form panel per form. 

  * Pop-up panelpanel assigned to a startup shell as a pop-up menu. It appears as a menu when the MENU mouse button is pressed. 

  * Session panela panel assigned to a startup shell as a panel. It appears as a floating panel that is available for the duration of the application session, irrespective of any other panel definitions made in the application or the current component. The session panel can be invoked from, but is not part of, the application window or component. 

You can organize the buttons in panel using separators to group buttons in the same row and new lines to organize them into multiline panels. 

On Windows platforms, the appearance of panels is also determined by settings in the initialization file. You can choose a predefined style that determines the colors, borders, and appearance of panels, or you can control these properties yourself. For more information, see [ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.") and Panel.

![Note icon](../images/note_icon.gif)Note: Panel objects are not supported in web applications.

**Subtopics**

  * [Defining and Using Panels](Define_a_panel.md)  
Panels are development objects that are used to create toolbars and palettes.
  * [Operation Buttons](OPERATION_BUTTONS.md)  
Operation buttons activate the operations of the form with which they are associated. If the form does not contain the named operation the button is disabled.

**Related Information**  

[ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")

[PanelColor](PANELCOLOR.md "Determines the background color of panels.")