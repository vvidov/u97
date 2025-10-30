[📋 Table of Contents](../toc.md)

---

# askmess

Display a message and wait for the user's response. 

askmess{/nobeep}{/question | /info | /warning | /error} %\

MessageText {~MessageTitle} {, Replies} 

## Switches

  * /nobeepthe terminal does not beep when the dialog box containing MessageText appears. This has no effect in the Web environment. 

  * /question, /info, /warning and /errorthese switches allow the severity of the message text to be graphically shown. 

The severity levels are mapped to the appropriate glyphs for the GUI under which the component is running. If you specify several levels of severity, the most severe switch of those specified is used. These switches are ignored in the Web environment. 

## Parameters

  * MessageTextstring, or field (or indirect reference to a field), variable, or function that evaluates to a string. The string has a maximum length of 512 bytes or ten lines. 

  * ~MessageTitlestring displayed as the title of the message dialog. If omitted, the title of the application is used.

  * Repliesstring, or field (or indirect reference to a field), variable, or function that evaluates to a string. The contents of the string should be as described as

Reply 1 , Reply 2 , ..., Reply n . If Replies is longer than 512 bytes, it is truncated to that length. It can contain up to 25 replies. 

## Return Values

The values returned in $status are: 

Value |  Description  
---|---  
0 |  When Replies argument omitted, reply was equivalent to No  
1 |  When Replies argument omitted, reply was equivalent to Yes  
n |  Number of the reply entered by the user. The first reply is 1, the second reply is 2, and so on.  
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The askmess statement displays MessageText in a dialog box, along with the specified replies. In character mode, MessageText appears on a single line. On Windows, a word-wrap mechanism is used for very long messages. 

Alternatively, you may include the string %%^ within MessageText to separate text that you want to appear on separate lines. In character mode, word-wrapping is not performed and %%^ is ignored; only a single line of text appears.

You can specify a title for the message dialog box using a tilde (~). For example:

     askmess/info "Are you sure you want to leave the application?~Confirmation","Yes,No"

Figure 1. Dialog with Title  
![askmess dialog with title bar](../images/askmessWithWinTitle.png)

## Number of Replies

The way in which the replies for MessageText appear in the dialog box depends on the number of replies specified: 

  * If Replies is omitted, the default replies (as specified in the language setup for the current language) appear as command buttons. The user responds by choosing a button. For example, the standard default replies for the language NL are 'Ja' and 'Nee'. 

  * If five or fewer replies are provided in Replies, each reply is available as a command button. The user responds by choosing a button. 

  * If between six and 25 replies are provided in Replies, the possible replies are presented as a radio group, with each reply displayed alongside an associated radio button. The user responds by choosing the desired reply and clicking the Accept button. 

  * If more than 25 replies are provided in Replies, only the first 25 are displayed (as a radio group); any remaining replies are ignored. 

## In a Web Application

The askmess statement is not supported in Web applications. However, its behavior can be emulated using predefined confirmation pages, or hyperlink answers. 

## In a Character-Mode Application

In a character mode application, you can use the assignment setting $OLDASKMESS to restore V5.1 functionality to the askmess statement.For more information, see $OLD_ASKMESS. 

The following example uses the askmess statement to ask the user to confirm that they want to clear modified data from a form: 

     ; trigger: Clear
    if ($formmod = 0)     ; check for no modification
    clear
    else
    askmess "Data is modified. Clear it?"
    if ($status = 1)   ; answer is in $status
    clear
    endif
    endif

The following example displays a dialog box with two buttons when the user selects a menu item to leave the application. The Cancel button gives the user a chance to change their mind about leaving the application. 

     ; trigger: <Option>
    askmess/question "Are you sure you want to leave the application?","Quit,Cancel"
    if ($status = 1)     ;user really wants to leave
       apexit
    else
       if ($status = 2)  ;user clicked Cancel
           return
       endif
    endif

**Related Information**  

message

[putmess](putmess.md "Append text to the message frame.")