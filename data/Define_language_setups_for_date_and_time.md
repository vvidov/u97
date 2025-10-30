[📋 Table of Contents](../toc.md)

---

# Define Date and Time Properties for Languages

The date and time are often displayed differently in different languages.

![Note icon](../images/note_icon.gif)Note: You can also control the formatting of date and time using $NLS_FORMAT and $NLS_LOCALE. For more information, see Language and Locale.

  1. Choose Utilities ► Deployment ► Language Setup ► Date-time Properties. 

  2. Enter the names of the months in the language for which you are creating the language setup.

  3. Enter the days of the week in the language for which you are creating the language setup. 

Note: Day number one is Monday.

  4. Specify a three-letter abbreviation for each day or month. 

It is advisable to use the International Standards Organization (ISO) standards. For example, SEP is the standard abbreviation for SEPTEMBER.

  5. Specify the default date, time, and date time display formats. 

Click >> to select from a list of display formats. The display format affects how Uniface handles date and time information in Proc code. If you do not specify a default, Uniface uses the following default formats:

     * DD-mmm-YYYY for dates.

     * hh:nn:ss for time.

     * dd-mmm-yyhh:nn:ss for datetimes.