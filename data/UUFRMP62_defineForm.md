[📋 Table of Contents](../toc.md)

---

# Define Form Properties

Define the properties specific to the geometry and appearance of current form component.

The icons for each property indicate where the property is definedat model or component level. 

![Note icon](../images/note_icon.gif)Note: The settings for position and size that you specify in this form are not the same as the absolute position and size that you can set using $windowproperties at run time. The form geometry is expressed here in columns and rows, whereas in $windowpropertiesit is expressed in pixils. The form size property does not take into account the size of panel and/or menus, whereas $windowproperties does. 

## Fields

  * [Title](TITLE_Title.md "Title displayed at runtime in the title bar of the form window or the browser tab of the server page. If not specified, specified, the component name is displayed.")

  * [Menu Bar](UPULL_MenuBar.md "Name of the menu bar initially displayed for the current form or application shell.")

  * Pop-up Menu

  * [Panel](UPANEL_Panel.md "This property specifies the name of the panel that is displayed with the form or application shell at runtime.")

  * [Panel Position](POSPANEL_PanelPosition.md "Position of the form or application shell panel when displayed at run time.")

  * [Color](UCOLOR_IndexedColor.md "Color code of a Uniface index color, which represents a combination of background and foreground colors")

  * [Clear Area](CLRSCRN_ClearFormArea.md "Indicates whether to clear the screen before and after running a form that runs another form.")

  * [Border](UBORDER_Border.md "Indicates whether a rectangular border is displayed around the form's outer edge.")

  * Unifield PropertiesUnifields: Blink, Unifields: Bright, Unifields: Inverse, Unifields: Underline

  * Width and Depth

  * Left and Top

  * [Header Depth](FHEAD_HeaderDepth.md "Number of header lines displayed at the top of the component in character mode. The remainder of the form is scrolled.")

**Related Information**  

[Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")