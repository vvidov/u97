[📋 Table of Contents](../toc.md)

---

# message

Display the specified string in the message line of the startup shell. 

message{/nobeep}{/error | /warning | /info} MessageText

message/clear MessageText

message/hint MessageText

## Switches

  * /nobeepthe terminal does not beep when MessageText is displayed. This switch has no effect in the Web environment.

  * /info, /warning, and /errordisplay the message in a dialog box that requires confirmation. In a GUI, these switches also display an icon showing the indicated severity. If you specify several levels of severity, the most severe switch of those specified is used. 

  * /clearclears the message line. In GUI mode, the message line is cleared, but the history list for the message line is not changed. In character mode, the 'Busy' indicator is restored, if necessary. 

  * /hintdisplays a message in the message line without logging it in the history list of the message line and without beeping. It is commonly used in the Field Gets Focus trigger to display hint information about the field. 

## Parameters

MessageTexttext to display; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string; maximum is 512 bytes.

## Return Values

None

## Use

message/error, message/warning, and message/info allowed in form and static server page components (and in service and report components that are not self-contained). 

message, message/nobeep, message/clear, and message/hint allowed in form, service, and report components. 

## Description

The message statement sends MessageText to the message line. 

In GUI mode, the location and appearance of the message line depends on the GUI in use. In character mode, the message line is defined as part of the startup shell definition. On Windows platforms, the message line is visible at the bottom of the startup shell (by default), but it is possible to hide or show it using the messageline property. For more information, see [MessageLine](messageline.md "The MessageLine property determines whether the message line is displayed at the bottom of the application window. This is used to display non-obtrusive messages to the user."). 

If the message needs to be written to a log file, use the $putmess statement and set $PUTMESS_LOG_FILE in the assignment file. 

In batch mode, all forms of the message statement write the message directly to the screen or to a batch log file, depending on your operating system settings. No user intervention is required. 

## Web Applications

You can use message with the switches /info, /error, or /warning to display an alert box. . The type of alert is not shown as an icon; instead, the message text is prefixed by the type. For example:

![Info message in USP](../images/messageInUsp.png)

![Tip icon](../images/tip_icon.jpg)Tip: For dynamic server pages, you can use the webmessage statement, which supports icons and enables you to control the size.

The following example displays the status code with the message statement, if a store operation was unsuccessful: 

     ; trigger: Store
    
    if ($status < 0)
       message "Store error number %%$status."
       rollback
    endif

**Related Information**  

[askmess](askmess.md "Display a message and wait for the user's response.")

[clrmess](clrmess.md "Clear all text from the message frame and message line.")

[help](helpnative.md "Display help information, either a Uniface help message or information from the native help system \(HTML page or WinHelp\).")

[putmess](putmess.md "Append text to the message frame.")

webmessage