[📋 Table of Contents](../toc.md)

---

# Define Window Properties

Define the window properties for the current form. 

The icons for each property indicate where the property is defined. 

## Fields

  * Window Type
  * [Caption](useTitle.md "Displays the form window with a title bar.")
  * [System Menu](systemMenu_SysMenu.md "Enables the system menu for this window.")
  * [Iconize](iconize_CanIconize.md "Determines whether the user can minimize the form or application window can be minimized at run time, and enables the Minimize/Restore button in the title bar.")
  * [Maximize](maximize_Maximize.md "Determines whether the user can maximize and restore the size of the form or application shell window using the Maximize/Restore button in the title bar.")
  * [Close](close_CanClose.md "Determines whether the user can close the form window by clicking the Close button in the title bar.")
  * [Resizable](resizable_CanResize.md "Determines whether the form or application window can be resized at runtime.")
  * [No Form Scrollbars](noFormScrollbar.md "Controls whether scrollbars are displayed on the form at runtime, if necessary.")
  * [Auto Close](AutoClose.md "Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.")

  * [Modality & Attachment](MODALITY_AND_ATTACHMENT.md "Specify the modality of a form, and whether it is attached or detached to its parent.")
  * [Direction](direction_Direction.md "Text orientation to use in the field or window")

  * [Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.")
  * [Layout State Storage](LayoutStorage.md "Determines how the layout state for forms and grid widgets is stored. Valid values are PROCESS, COMPONENT, or INSTANCE.")

  * [Image Type](UIMGTYPE_ImageType.md "Type of image to use.")
  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")
  * [Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.")
  * Vertical Alignment
  * [Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.")
  * Vertical Scaling
  * [Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times")
  * [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")
  * [Overlay Parent](OverlayParent_TabPage.md "Name of a contained form instance that the current form will overlay.")

  * [Overlay Previous Form](MOVABLE_OverlayPreviousForm.md "Specify whether the form can be moved.")
  * [Hide Previous Forms](HIDESTACK_HIdePreviousForms.md "Indicates whether other open forms are removed from the display when this form is run.")

## How to

Before you define window properties, select the Default Project GUI. Choose  Utilities  ► Preferences  ► General . 

**Related Information**  

[Defining a Single Document Interface (SDI)](definingSDIForms.md "By default, Uniface forms use a Multiple Document Interface \(MDI\), but it is possible to set window properties to force Single Document Interface \(SDI\) behavior.")

[Defining Popup Forms](DefiningPopupForms.md "Use the Window Type and other component instance properties to define a popup form.")