[📋 Table of Contents](../toc.md)

---

# Datepicker

The DatePicker DSP widget enables the user to select a date from a drop-down calendar. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  DatePicker   
Physical Widget Name |  htmlinput(html:type=date)  
Standard Triggers |   
Extended Triggers |  OnBlur OnChange OnSyntaxError OnSyntaxErrorResolved  
  
## Description

By default, the DatePicker widget is mapped to the HTML date input control (<input type="date">). Its appearance depends on the browser and operating system. Browsers that support this type will display a native date picker when the user tries to enter a date. 

If the browser does not support the date input type, the text type is used, and field value is formatted based on the Uniface display format.

![Note icon](../images/note_icon.gif)Note: A number of browsers do not support the DatePicker HTML5 control. These include Microsoft Internet Exporer, Mozilla Firefox, and Safari on Windows. Mobile browsers usually do support this control.

Figure 1. Date Picker in Chrome on Windows 7  
![Graphical content.](../images/datepicker.png)

Figure 2. Date Picker on Android Phone  
![Datepicker widget displayed in Uniface Previewer App on Android mobile phone](../images/DatePicker_android.png)

## Widget Properties

The DatePicker widget supports HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

The following restrictions apply:

  * For the Text Alignment (style:text-align) property, the value justify is not supported.

## Restrictions on Display Formats

There are some differences in the way that display formats for date and time values are applied when type=date is used. 

  * Strings are formatted according based on the locale setting, so display formats such as Aa, aa, AA have no influence. 

  * Numbers are formatted as two digits (with a leading 0 if necessary), so display formats zd, zm, zw and zn are ignored. They are treated as if they were dd, mm, ww, and nn.

  * Displays format xxxx is not supported. If it is set, the literal string xxxx is output. 

  * Era correction (+-nnn) is not supported. 

  * The browser locale is used to format dates and times. The displays format $NLS(formatpattern) is treated as if it were formatpattern.

  * The display format $NLS(short, datim) is always formatted as $NLS(short, date) followed by $NLS(short, time)

  * $NLS(full, date) is always formatted as the full day name followed by $NLS(long, date).

For more information, see [Display Formats for Date and Time Data](displayFormatsDateTime.md "Display formats for date and time data typically apply a pattern to the data. For example, you can indicate whether you want a short form of the date or a long form, and whether to use space, slashes, or dashes as separators.").

**Related Information**  

[Display Formats for Date and Time Data](displayFormatsDateTime.md "Display formats for date and time data typically apply a pattern to the data. For example, you can indicate whether you want a short form of the date or a long form, and whether to use space, slashes, or dashes as separators.")