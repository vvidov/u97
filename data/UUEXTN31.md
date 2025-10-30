[📋 Table of Contents](../toc.md)

---

# Define Component Profile

Define a reusable retrieve profile to retrieve components for updates. 

Specify a retrieve profile in any combination of fields on the form. Click OK to save the profile and enable it. The retrieve profile is valid only for the current Uniface session. 

## Fields

  * [Name](NAME_GLOBAL_UPDATES_COMPONENTS.md "Enter the name of the component to be updated, or a retrieve profile.")

  * [Description](GLOBAL_UPDATES_DESC.md "A description that you can use for information and retrieval purposes.")

  * [Template Name](TEMPLATE_COMP_TEMP.md "Name of the template on which this component is based. This field is display-only.")

  * [Behavior](FTYP_ComponentBehavior.md "Behavior characteristics of the current component.")

  * [Library](LIBRAR_Library.md "Specifies the library containing the global objects used by the component or startup shell. If no library is specified, the library defined for the application startup shell is used. Otherwise, SYSTEM_LIBRARY is used as the default.")

  * [Menu Bar](MENU_GU_COMPONENTS.md "Specify the name of, or a retrieve profile for, the menu bar for the forms to update.")

  * [Panel](PANEL_GU_COMPONENTS.md "Specify the name of, or a retrieve profile for, the panel for the forms to update.")

  * [Panel Position](POSPANEL_PanelPosition.md "Position of the form or application shell panel when displayed at run time.")

  * [Template Name](TEMPLATE_COMP_TEMP.md "Name of the template on which this component is based. This field is display-only.")

  * Unifields: Inverse

  * Unifields: Bright

  * Unifields: Blink

  * Unifields: Underline

  * [Color](UCOLOR_IndexedColor.md "Color code of a Uniface index color, which represents a combination of background and foreground colors")

  * [Header Depth](FHEAD_HeaderDepth.md "Number of header lines displayed at the top of the component in character mode. The remainder of the form is scrolled.")

  * [Keep Data in Memory](UKEEPDATA_KeepData.md "Indicates whether the form data is kept in memory when the form is closed.")

  * [Drop Component from Memory](UDROPCOMPONENT_DropComponent.md "Indicates whether to drop the component definition from the component stack in memory.")

  * [Clear Area](CLRSCRN_ClearFormArea.md "Indicates whether to clear the screen before and after running a form that runs another form.")

  * [Border](UBORDER_Border.md "Indicates whether a rectangular border is displayed around the form's outer edge.")

  * Top, Left, Width, Depth

  * [Overlay Previous Form](MOVABLE_OverlayPreviousForm.md "Specify whether the form can be moved.")

  * [Hide Previous Forms](HIDESTACK_HIdePreviousForms.md "Indicates whether other open forms are removed from the display when this form is run.")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")

**Related Information**  

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")