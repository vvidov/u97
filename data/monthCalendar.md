[📋 Table of Contents](../toc.md)

---

# Month Calendar

The calendar widget displays a month calendar to enable the user to select a date.

Characteristic |  Description  
---|---  
Logical Widget Name: |  MonthCalendar  
Physical Widget Default Definition:  |  umonthcalendar  
Standard Triggers: | 

  * Start Modification when changing the date
  * Value Changed when leaving the field after changing the date in the calendar

Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The month calendar widget implements a calendar-like user interface that enables the user to easily enter a date. It also enables the application to obtain and set the date information in the control using existing data types. It wraps the Microsoft Windows Calendar control.

You can use the widget with fields that have a value of type string in the format yyyymmdd. The widget cannot be used if the field uses layout shorthand codes for dates or if the windows control does not accept years before 1752 and beyond 9999. For example, if you use the field layout code DIS (dd-MMM-yyyy) with the calendar widget, the date is not changed. 

If the field value is empty, the widget shows the current date at the bottom of the widget, but also displays a message to Select a date. 

The user can enter a date by selecting it in the control:

  * To select the year, click the header. This activates a spin button to select the year. 

  * To select the month, click the header. This activates a drop-down list of months.

  * To select the day, click the date in the calendar

## Language and Date-Time Formats

The Month Calendar widget uses the Windows Regional and Language options to determine the language used for the name of the month and day of the week, and the format of Today's Date. The value of $LANGUAGE or Language Setups have no effect on these properties. However, they can be used to control the language of the following messages: 

  * 4800 - Select a date. 

  * 4801 - Date was out of range. 

Use $text to provide language-specific version of these messages. 

## Colors in Calendars

![Note icon](../images/note_icon.gif)Note: Changes to widget font and color settings in the Month Calendar are supported only in Windows Classic mode. They cannot be applied when Windows visual styles are in effect, for example when a theme is applied or in Windows 8. 

The Month Calendar widget supports the standard Uniface field colors, including true colors. You can use functions such as $fieldvideo and $currocvideo to define the colors. The colors defined with these functions are applied to the background color displayed between months, and the color used to display text within a month. The color can be overwritten with the widget's color properties, such as Background Color, Foreground Color, Month Background Color, and so on. 

For example, the following code sets the calendar widget to a steel blue. 

     $fieldproperties(FIELD)= "backcolor=lightsteelblue4; monthbackcolor=lightsteelblue;titlebackcolor=lightsteelblue1; titleforecolor=lightslategray; trailingforecolor=lightyellow2; forecolor=black"

![Graphical content.](../images/monthCalendar_steelBlue.jpg)

## Widget Properties

Table 1. Month Calendar Properties Property |  Physical Name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Month Background Color](monthBackgroundColor.md "Background color displayed for the month.") |  MonthBackColor |  Yes  
Circle Today's Date |  TodayCircle |  Yes  
[First Day of Week](firstdayofweek.md "Numeric value representing the day that is considered to be the first day of the week, with Monday as 0 and Sunday as 6.") |  FirstDayOfWeek |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  No  
Show Today's Date |  Today |  Yes  
Title Background Color |  TitleBackColor |  Yes  
Title Foreground Color |  TitleForeColor |  Yes  
Trailing Foreground Color |  TrailingForeColor |  Yes  
Week Numbers |  WeekNumbers |  No  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   
  
In the following example, $date gives the current date in yyyymmdd format, assigning it directly to the calendar widget.. 

     Date = $date