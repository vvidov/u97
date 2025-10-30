[📋 Table of Contents](../toc.md)

---

# webmessage

Displays a message in a dialog box in the browser. 

webmessage /info | /warning | /error Message {, PropertyList}

## Switches

/info, /warning, /errorspecify the message severity; the dialog box displays a matching icon.

## Parameters

  * Messagemessage to be displayed. The interpretation of the message depends on the switch.

  * PropertyListassociative list of one or more of the following property names,controlling the size and content of the dialog:

    * xsizehorizontal size in pixels; value must be from 100 through 800. 

    * ysizevertical size in pixels; value must be from 100 through 500.

    * buttontexttext on the confirmation button; default is OK is used. Text is truncated at 128 characters.

    * titletext of the title bar. When not defined, Uniface is used. Text is truncated at 128 characters.

## Return Values

None

## Use

Only for use in dynamic server pages.

## Description

webmessage produces an asynchronous message box and does not stop JavaScript execution. Calling this function three times in a row causes three message boxes to appear in the browser.

The dimensions of the message box can be controlled by xsize and ysize in the PropertyList. If they are not defined, the message box is sized to fit the data, with the minimum dimension of approximately 400 pixels. If the text is too long to fit, the message box wraps the text and displays a scroll bar. 

![Note icon](../images/note_icon.gif)Note: For predictable behavior, it is recommended that you define at least the xsize of the message box.

The appearance of the message dialog is determined the uwindow.css stylesheet. You can change the look and feel of the dialog by editing this file. 

The message severity, as indicated by the switch used, is by the following icons.

Table 1. Message Severity Icons Icon |  Severity  
---|---  
![Graphical content.](../images/info.gif) |  Info  
![Graphical content.](../images/warning.gif) |  Warning  
![Graphical content.](../images/error.gif) |  Error  
  
Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced