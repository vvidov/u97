[📋 Table of Contents](../toc.md)

---

# Define TabEx Properties

Define the properties of the TabEx widget.

For more information, see [TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.").

## How to

[Defining and Activating Tabs](Using_tab_wdigets.md "To use the tab widget, you need to create a main form that contains the tab widget, and one or more additional forms to contain the contents to be displayed in each tab page. You can then use Proc to activate the tab pages, set form focus, navigate between tabs, and control how tabs are closed. You can also dynamically control the appearance of the TabEx version of the tab widget")

## Properties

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
[Page Name and Tab Label Text](UUGENTABDUMVALREPVALUE.md "The Page Name is the name of the contained form or form instance name to be assigned as a tab page. The Tab Label Text is the text displayed on the tab at runtime.") |  |  Yes  |  These properties are not mapped to widget properties but are handled as a ValRep list.  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  |  Font used to display the text in this widget.  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  |  Font for the label associated with this widget.  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes |  Size of the margin, on all sides of the widget, when it is attached to at least one window border.  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes  |  Defines a rectangle to use as position reference for a popup form, in character cells or pixels.  
Tabs  
[Tab Width](TabWidth.md "The Tab Width widget property sets all tabs to the specified width, in character cells.") |  TabWidth |  Yes  |  Size of the tabs, in character cells; overrides the Fixed Width property.  
[Tab Height](TabHeight.md "The Tab Height widget property defines the height of all tabs in the widget, in character cells.") |  TabHeight |  Yes  |  Height of all tabs in the widget, in character cells   
[Tab Offset](TabOffset.md "The Tab Offset property defines the number of character cells or pixels that the edge of the tab strip is from edges of the widget.") |  TabOffset |  Yes  |  Offset of the tab strip in the widget.   
[Tab Space](TabSpace.md "The Tab Space widget property defines the size of the space to be displayed between tabs, in either pixels or character cells.") |  TabSpace  |  Yes  |  Space between the tabs in the widget.  
[Tab Line Width](TabLineWidth.md "The Tab Line Width property defines the width of the tab line in pixels. It is overridden if Frame is true.") |  TabLineWidth |  Yes  |  Width of the tab line in pixels; maximum is 4 pixels.  
[Frame Width](FrameWidth.md "Width of the border around the widget in pixels. Default is 1 pixel.") |  FrameWidth |  Yes  |  Width of the border line when Frame is true.   
[Tab Position](TABPOS_TabPosition.md "The Tab Position widget property determines where the tab strip is located.") |  TabPos |  No  |  Position of the tab strip in the tab widget area.   
[Tab Orientation](TabOrientation.md "The Tab Orientation widget property specifies the orientation of the tab strip.") |  TabOrientation |  Yes |  Orientation of tabs in a tab strip: horizontal, stack, or accordion.  
[Tabs Alignment](TabsAlignment.md "The Tabs Alignment widget property determines how tabs in a horizontal strip are aligned.") |  TabsAlignment |  Yes  |  Alignment of tabs in a horizontal strip.  
[Label Alignment](LabelAlignment.md "The Label Alignment widget property defines how labels are aligned in stacked and accordion tabs.") |  LabelHalign |  Yes  |  Defines how labels are aligned In stacked tabs.   
[Label Image Alignment](ImageLabelAlign.md "The Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text..") |  ImageLabelAlign |  Yes  |  Defines the position of the image relative to the label text when the tab or button label specifies both an image and a text.   
Label Image Size ([Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.")) |  ImgSize |  No |  Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.  
|  [Padding](padding.md "Size of the padding around the label content of a command button or TabEx tab, in pixels.") |  Yes  |  Size of the padding around the label content of a TabEx tab, in pixels.  
|  [TabButton](TabButton.md "Determines whether the active tab displays a button, such as a Close button, that executes the onTabButton extended trigger when clicked") |  Yes  |  Determines whether the active tab displays a button, such as a Close button, that executes the onTabButton extended trigger when clicked.   
Images  
[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.") |  ImgDefault  |  Yes |  Image defining the tab. The bigger the image the bigger the tab. Overrides the Tabcolors.   
[Hover Image](ImgHover.md "The Hover Image widget property specifies the image to use when the mouse cursor hovers over the button or tab.") |  ImgHover |  Yes |  Image of the tab when the mouse cursor hovers over it  
[Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.") |  ImgSelect |  Yes |  Image of the tab when it is selected.  
[Tab Strip Image](TabStripImage.md "The Tab Strip Image widget property specifies an image that can be used as a background for the complete horizontal tab strip.") |  TabStripImage  |  Yes  |  Image that fills the area beyond the tabs in a single-line horizontal tab with the given image.   
|  [TabButtonImg](TabButtonImg.md "Specifies an image to be used for the tab button, if enabled.") |  Yes  |  Image to be used for the tab button, if enabled.   
|  [TabButtonImgHover](TabButtonImgHover.md "Specifies an image to be used for the tab button, if enabled, when the mouse cursor hovers over the tab button.") |  Yes  |  Image that is displayed when the mouse cursor hovers over the tab button. if enabled.   
Colors  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor  |  Yes  |  Background color, including the tab strip. The tab area is overlaid by a form but the tab strip area can show the background color.  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor  |  Yes  |  Text color. When not defined, the color is defined by Windows.  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes  |  Color of the selected or active tab  
[Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.") |  ForeColorSelect  |  Yes  |  Text color of the selected tab. Default is value of Foreground Color  
[Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.") |  BackColorHover  |  Yes  |  Color of tab when the mouse cursor hovers over it.   
[Hover Foreground Color](ForeColorHover.md "The Hover Text Color \(ForeColorHover\) widget property specifies the color of the text when the mouse cursor hovers over the widget.") |  ForeColorHover |  Yes  |  Color of the text when the mouse cursor hovers over the widget  
[Tab Line Color](TabLineColor.md "The TabLineColor \(Tab Line Color\) widget property defines the color of the line displayed under tabs in the tab strip. It is ignored if the widget has a frame.") |  TabLineColor |  Yes  |  Color of the line just below the tab strip.  
[Active Tab Line Color](ActiveTablLineColor.md "The Active Tab Line Color widget property displays a line of the specified color at the bottom of the active tab.") |  Active TabLineColor |  Yes  |  Color of the tab line underneath the active tab  
[Frame Color](FrameColor.md "The FrameColor widget property determines the color of the frame around the widget, if a frame is specified.") |  FrameColor |  Yes  |  Color of the widget border.  
[Tab Colors](TabColors.md "The Tab Colors widget property defines one or more colors that can be used for the individual tabs.") |  TabColors |  Yes  |  A comma separated list of colors for the individual tabs; can include more or fewer colors than the number of tabs; overridden by the Image Default.  
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.") |  BackColorFill  |  Yes |  Determines whether the background color is styled with a flat or gradient color.  
  
**Related Information**  

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")