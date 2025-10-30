[📋 Table of Contents](../toc.md)

---

# Define Component Property Updates

Define global updates for the properties of components. 

Apply updates to all components currently retrieved in the update session. These updates are not saved for subsequent Uniface sessions. 

![Caution icon](../images/caution_icon.jpg)Caution:

Any changes you make with the Global Updates function can significantly alter the behavior of your application. Also, any data constraints that normally apply to parameters are not checked when performing global updates. Therefore, perform global updates only if you are an expert user.

## Fields

  * General Properties

    * [Description](Description_UDESCR.md "Brief description of the development object.")

    * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

    * [Library](LIBRAR_Library.md "Specifies the library containing the global objects used by the component or startup shell. If no library is specified, the library defined for the application startup shell is used. Otherwise, SYSTEM_LIBRARY is used as the default.")

    * [Template Name](TEMPLATE_COMP_TEMP.md "Name of the template on which this component is based. This field is display-only.")

    * [Behavior](FTYP_ComponentBehavior.md "Behavior characteristics of the current component.")

    * [Read Translation Table](RIBIN_ReasTranslationTable.md "Keyboard translation table used to convert field data upon input")

    * [Write Translation Table](RIBOUT_WRiteTranslationTable.md "Keyboard translation table used to convert field data upon output")

    * [Keep Data in Memory](UKEEPDATA_KeepData.md "Indicates whether the form data is kept in memory when the form is closed.")

    * [Drop Component from Memory](UDROPCOMPONENT_DropComponent.md "Indicates whether to drop the component definition from the component stack in memory.")

  * Component-Specific Properties

    * [Title](TITLE_Title.md "Title displayed at runtime in the title bar of the form window or the browser tab of the server page. If not specified, specified, the component name is displayed.")

    * [Menu Bar](UPULL_MenuBar.md "Name of the menu bar initially displayed for the current form or application shell.")

    * Pop-up Menu

    * [Panel](UPANEL_Panel.md "This property specifies the name of the panel that is displayed with the form or application shell at runtime.")

    * [Panel Position](POSPANEL_PanelPosition.md "Position of the form or application shell panel when displayed at run time.")

    * [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") and [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")

    * [Header Depth](FHEAD_HeaderDepth.md "Number of header lines displayed at the top of the component in character mode. The remainder of the form is scrolled.")

    * Unifield PropertiesUnifields: Blink, Unifields: Bright, Unifields: Inverse, Unifields: Underline

    * GeometryLeft, Top, Width and Depth

    * [Border](UBORDER_Border.md "Indicates whether a rectangular border is displayed around the form's outer edge.")

    * [Clear Area](CLRSCRN_ClearFormArea.md "Indicates whether to clear the screen before and after running a form that runs another form.")

    * [Self-Contained](USCONTAINED_SekfContained.md "Indicates whether the component can run on a server without reference to global objects or user interface.")

    * [State Managed By](USTATEMANAGEDBY_StateManagesBy.md "Mechanism used to manage state for the component.")

  * Window Properties

    * [Overlay Previous Form](MOVABLE_OverlayPreviousForm.md "Specify whether the form can be moved.")

    * [Hide Previous Forms](HIDESTACK_HIdePreviousForms.md "Indicates whether other open forms are removed from the display when this form is run.")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")