[📋 Table of Contents](../toc.md)

---

# TabEx

The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.

Characteristic |  Description  
---|---  
Logical Widget Name: |  TabEx  
Physical Widget Name: |  utabex  
Standard Triggers: |  Value Changed  
Extended Triggers: |  [Resized](Resized.md "The extended trigger Resized is fired when the parent form is started, and whenever the widget is resized \(which is only possible if the Attach property is set\)."), [onTabButton](onTabButton.md "The onTabButton extended trigger is used to implement the processing that should occur when a user clicks the tab button, if present, in the active tab of the TabEx widget.")  
Supported in Grid?: |  No  
  
## Widget Properties

Table 1. Widget Properties for TabEx. 

If no properties are set, the tabs are displayed according to the Windows theme.

Property Name |  Physical Property Name |  Dynamic? |  Description  
---|---|---|---  
General   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame  |  Yes  |  Displays a single pixel border around the widget.  
[Multiple Rows](MULTI_MultipleRows.md "This widget property determines whether tabs are distributed over multiple rows if the width of all tabs together exceeds the width of the tab widget.") |  Multiline |  Yes  |  Tabs are distributed over multiple rows if the width of all tabs together exceeds the width of the tab widget.  
[Fixed Tab Width](FixedWidth.md "The FixedWidth widget property determines whether the biggest label in tab set defines the tab size used for all tabs, or the tab size varies with its label.") |  FixedWidth |  No  |  For backward compatibility.   
[Justified](Justify.md "Justifies the tabs so that they occupy the full width of the tab widget.") |  Justify |  Yes  |  Tabs are sized to collectively occupy the full width of the tab widget. Overrides the Tab Width, Tabs Alignment and Fixed Tab Width properties.  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  |  Attach the widget to one or more edges of the form, form window border, or split bar at run time.   
Page Name and Tab Label Text |  |  Yes  |  These properties are not mapped to widget properties but are handled as a ValRep list.  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  |  Font used to display the text in this widget.  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  |  Font for the label associated with this widget.  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes |  Size of the margin, on all sides of the widget, when it is attached to at least one window border.  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes  |  Defines a rectangle to use as position reference for a popup form, in character cells or pixels.  
Tabs  
Tab Width |  TabWidth |  Yes  |  Size of the tabs, in character cells; overrides the Fixed Width property.  
Tab Height |  TabHeight |  Yes  |  Height of all tabs in the widget, in character cells   
Tab Offset |  TabOffset |  Yes  |  Offset of the tab strip in the widget.   
Tab Space |  TabSpace  |  Yes  |  Space between the tabs in the widget.  
Tab Line Width |  TabLineWidth |  Yes  |  Width of the tab line in pixels; maximum is 4 pixels.  
[Frame Width](FrameWidth.md "Width of the border around the widget in pixels. Default is 1 pixel.") |  FrameWidth |  Yes  |  Width of the border line when Frame is true.   
Tab Position |  TabPos |  No  |  Position of the tab strip in the tab widget area.   
Tab Orientation |  TabOrientation |  Yes |  Orientation of tabs in a tab strip: horizontal, stack, or accordion.  
Tabs Alignment |  TabsAlignment |  Yes  |  Alignment of tabs in a horizontal strip.  
[Label Alignment](LabelAlignment.md "The Label Alignment widget property defines how labels are aligned in stacked and accordion tabs.") |  LabelHalign |  Yes  |  Defines how labels are aligned In stacked tabs.   
[Label Image Alignment](ImageLabelAlign.md "The Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text..") |  ImageLabelAlign |  Yes  |  Defines the position of the image relative to the label text when the tab or button label specifies both an image and a text.   
Label Image Size ([Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.")) |  ImgSize |  No |  Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.  
|  [Padding](padding.md "Size of the padding around the label content of a command button or TabEx tab, in pixels.") |  Yes  |  Size of the padding around the label content of a TabEx tab, in pixels.  
|  [TabButton](TabButton.md "Determines whether the active tab displays a button, such as a Close button, that executes the onTabButton extended trigger when clicked") |  Yes  |  Determines whether the active tab displays a button, such as a Close button, that executes the onTabButton extended trigger when clicked.   
Images  
[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.") |  ImgDefault  |  Yes |  Image defining the tab. The bigger the image the bigger the tab. Overrides the Tabcolors.   
[Hover Image](ImgHover.md "The Hover Image widget property specifies the image to use when the mouse cursor hovers over the button or tab.") |  ImgHover |  Yes |  Image of the tab when the mouse cursor hovers over it  
[Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.") |  ImgSelect |  Yes |  Image of the tab when it is selected.  
Tab Strip Image |  TabStripImage  |  Yes  |  Image that fills the area beyond the tabs in a single-line horizontal tab with the given image.   
|  [TabButtonImg](TabButtonImg.md "Specifies an image to be used for the tab button, if enabled.") |  Yes  |  Image to be used for the tab button, if enabled.   
|  [TabButtonImgHover](TabButtonImgHover.md "Specifies an image to be used for the tab button, if enabled, when the mouse cursor hovers over the tab button.") |  Yes  |  Image that is displayed when the mouse cursor hovers over the tab button. if enabled.   
Colors  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor  |  Yes  |  Background color, including the tab strip. The tab area is overlaid by a form but the tab strip area can show the background color.  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor  |  Yes  |  Text color. When not defined, the color is defined by Windows.  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes  |  Color of the selected or active tab  
[Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.") |  ForeColorSelect  |  Yes  |  Text color of the selected tab. Default is value of Foreground Color  
[Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.") |  BackColorHover  |  Yes  |  Color of tab when the mouse cursor hovers over it.   
[Hover Foreground Color](ForeColorHover.md "The Hover Text Color \(ForeColorHover\) widget property specifies the color of the text when the mouse cursor hovers over the widget.") |  ForeColorHover |  Yes  |  Color of the text when the mouse cursor hovers over the widget  
Tab Line Color |  TabLineColor |  Yes  |  Color of the line just below the tab strip.  
[Active Tab Line Color](ActiveTablLineColor.md "The Active Tab Line Color widget property displays a line of the specified color at the bottom of the active tab.") |  Active TabLineColor |  Yes  |  Color of the tab line underneath the active tab  
[Frame Color](FrameColor.md "The FrameColor widget property determines the color of the frame around the widget, if a frame is specified.") |  FrameColor |  Yes  |  Color of the widget border.  
[Tab Colors](TabColors.md "The Tab Colors widget property defines one or more colors that can be used for the individual tabs.") |  TabColors |  Yes  |  A comma separated list of colors for the individual tabs; can include more or fewer colors than the number of tabs; overridden by the Image Default.  
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.") |  BackColorFill  |  Yes |  Determines whether the background color is styled with a flat or gradient color.  
  
## Description

The TabEx widget provides a way of organizing data or organizing an application. You can use it to present multiple instances of the same form, but with different data retrieved. Or you can display instances of completely different forms. Unlike the Tab widget, it provides many properties that enable you to customize its appearance and behavior. 

![Tip icon](../images/tip_icon.jpg)Tip: 

The TabEx widget is more flexible and customizable than the Tab widget. You can switch all existing Tab fields to use the TabEx widget by assigning the physical widget utabex to the logical widget Tab in the .ini  file. For example: 

     [widgets]
    ;Tab=utab   ; old mapping
    Tab=utabex  ; new mapping
    TabEx=utabex

## Defining and Activating Contained Forms in Tabs

The collection of forms is defined by the field's ValRep, and each form called by the tab widget must be explicitly activated using an activate statement. You can use the Execute trigger of the parent form where the tab widget is drawn to initially activate all the forms that are called as tab pages. For example:

     ;Execute trigger of form containing the tabex widget
    ; Create ValRep ![Reference to callout number 1](../images/zzCallout1.png)
    putitem/id $valrep(TABFLD), "mail", "mail.png!Mail"  
    putitem/id $valrep(TABFLD), "contacts", "contacts.png!Contacts"
    putitem/id $valrep(TABFLD), "calendar", "calendar.png!Calendar"
    
    ; Create instances of contained forms ![Reference to callout number 2](../images/zzCallout2.png)
    newinstance "MAILLST", "mail"
    newinstance "CONTACTLST", "contacts"
    newinstance "AGENDA", "calendar"
    
    TABFLD = "mail" ![Reference to callout number 3](../images/zzCallout3.png)
    activate TABFLD ![Reference to callout number 4](../images/zzCallout4.png)

![Callout number 1](../images/zzCallout1.png)|  Create the ValRep of the tab field. The Representation part of each ValRep item can contain text, both an image and text, or just an image. For more information, see ValRep List Syntax.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create a ne instance of each contained form in the ValRep.  
![Callout number 3](../images/zzCallout3.png)|  Assign one of the instances to the tab field.  
![Callout number 4](../images/zzCallout4.png)|  Activate the instance specified by the tab field.  
  
![Note icon](../images/note_icon.gif)Note: To test a tab widget, you need to create a startup shell that activates the form containing the tab widget. If you run this form in test mode in the development environment, you can check the appearance of the tabs, but the contained forms are not displayed.

## Contained Forms

The forms activated by the tab widget must have the Window Type set to Contained Form. This property automatically defines a form as non-modal and attached, and overlays the previous form. 

When defining and testing a tab widget, take into account the following points:

  * If you use the syntax definition NED to disable a contained form, the tab label is not dimmed. This is because the contained form is separate from the tab label.

  * You cannot make a contained form non-editable from the tab widget definition.

  * You cannot test a contained form individually. If you want to test a contained form separately from the tab widget, you must change the window type of the form from Contained Form to the relevant window type.

  * The contained forms in the tab widget are non-modal attached forms, so if a user changes a field or key field in a contained form, and then edits a field on the parent form, the Leave Modified Key and Leave Field triggers are _not_ activated. This is because the field does not lose focus and therefore cannot be validated. If there is an error, for example an illegal duplicate key is created, it will not be detected until the user tries to store the occurrence in the database.

To force field validation for each entity in a contained form, in the Form Loses Focus trigger, assign the primary and candidate key fields to themselves and write an explicit validateocc or validatekey statement. This forces Uniface to fill the field with values, so that you can explicitly perform the field validation. For example:
        
        ;trigger FormLosesFocus 
          PK1 = PK1
          PK2 = PK2
          validatekey

  * Uniface supports a two-phase close for Accept and Quit actions in attached component instances, and thus in contained forms. (By definition, a contained form is an attached instance.) 

Depending on the original request (Accept or Quit), the Accept or Quit operation or trigger of all involved tab instances is fired, starting with the child instances and then from the bottom up to the instance that originated the close request. If one of the involved instances leaves the Accept or Quit trigger with a negative value in $status the close sequence is canceled without closing any of the involved instances, even if some instances have already returned 0 in $status. Proc code in the Quit/Accept trigger of every instance determines whether the instance agrees to the close request.

  * The CLOSECONTEXT initialization setting determines whether a Quit request is sent to the contained form or the parent form when the Close caption button is clicked.

  * Panels are not shown in a contained form. If the form containing the tab widget has a panel, that panel will be used by the contained form. However, for user-defined buttons in the panel to work in the contained form, the operations also need to be defined in the Operations trigger of the individual contained forms.

## Tab Size

It is good practice to let the labels in the tab widget define the size of the tab, rather than using the Tab Width property. This ensures that the tab widget design is independent of the screen resolution.

If you are using an image in the tab, you can use an image with a small width which is stretched to fill the tab according to the label size.

## Widget Size

The size of the TabEx widget can be changed if its Attach property is set. After the parent form is resized, the Resized extended trigger is fired, with the new widget dimensions as input parameters. You can add code to this trigger that displays a different form that is more appropriate to the new size.

## Scrolling

By default, the tab strip is displayed as a single horizontal line. If the sum of the tab widths exceeds the width of the tab widget, scroll buttons are displayed to enable the user to scroll tabs into view. Each click on a scroll button moves the tab strip exactly the width of the left-most tab in the horizontal tab strip. For the left vertical tab strip the bottom tab defines the scroll increment, vice versa when the tab strip is on the right site the top most tab defines the scroll amount.

**Related Information**  

Tab

Defining and Activating Tabs

[Attached Component Instances](closingAttachedInstances.md "Uniface uses a two-phase close mechanism for attached component instances.")

ValRep Lists for Widgets