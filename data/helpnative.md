[📋 Table of Contents](../toc.md)

---

# help

Display help information, either a Uniface help message or information from the native help system (HTML page or WinHelp).

help (/id |/topic | /keyword) Parameters | {/noborder} 

help {/noborder} HelpMessage {, VertPos, HorizPos{, VertSize, HorizSize}} 

help/id Topic, ChmFile

help/topic Topic {, LogicalName} | 

help/keyword Keyword {, LogicalName} 

## Switches

  * /idretrieves and displys an online help topic in a CHM file based on its numeric context ID

  * /topicretrieves and displays an online help topic, index, or table of contents from the native help system

  * /keywordretrieves and displays help about a keyword from a WinHelp file

  * /noborderin character mode, displays the form window for USYS:USYSTXT without a border. The switch is ignored in GUI mode and also within the Web environment. 

## Parameters

  * Topicstring, or field (or indirect reference to a field), variable, or function that evaluates to a string that identifies the help topic. If Topic is an empty string (""), the index or table of contents for the native help is displayed. 

  * LogicalNamestring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If LogicalName is present, Uniface gets the location of the help file from the system initialization file (for example, the .ini file). If the argument LogicalName is omitted or if the logical name is not found in the initialization file, the logical name DEFAULT is used. 

  * Keywordstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If Keyword is an empty string ("") or is not found, the native help engine displays an error message. 

  * HelpMessagestring, or a field, variable, or function that evaluates to a string. Often, the function $text is used, referring to a global help text or message.

  * VertPos, HorizPos, VertSize, and HorizSizeposition and size of the help form, expressed in character cells. If the help text is larger than the size defined, vertical and horizontal scroll bars appear as needed. By default, the help window appears with a size that exactly fits the help text being displayed. These arguments have no effect in the Web environment. 

## Return Values

Table 1. Values Returned in $status Value  |  Meaning   
---|---  
1 |  Uniface help form was exited with ^ACCEPT.   
0  |  Native help successfully started. This value is always returned in the Web environment.  Uniface help form was left with ^QUIT.   
-1 |  Uniface help form USYS:USYSTXT.frm could not be found.   
-2 |  Uniface help form is not correct.   
-3  |  Unable to start native help.   
-4  |  Platform does not support native help. (If this case you may want to use the help statement to provide help information.)   
-5  |  Native help does not support the requested option.   
-6  |  Unable to map logical name.   
-7  |  Requested topic or keyword not found.   
  
Table 2. Values commonly returned by $procerror following help Value  |  Error constant  |  Meaning   
---|---|---  
-350  |  <UHLPERR_STARTUP> |  Unable to start help.  Uniface form USYS:USYSTXT.frm is missing or is not correct.   
-351  |  <UHLPERR_PLATFORM> |  Platform does not support native help. (In this case you may want to use the help [native] statement to provide help information.)   
-352  |  <UHLPERR_LOGICAL_NAME> |  Unable to map logical name.   
-354  |  <UHLPERR_OPTION> |  Native help does not support the requested option.   
-353  |  <UHLPERR_TOPIC> |  Requested help topic or keyword not found.   
  
## Use

Allowed in form components (and in service and report components that are not self-contained). 

## Description

When used with the /id switch, the help statement starts the specified Microsoft Help file (.chm) and displays the help file corresponding to the context ID. When using this switch is used, an initialization file that maps the id to the topic must be provided in the same directory as the CHM file.

For example, in the Development Environment itself, the Uniface Library is started using the /id switch to display help about the current form or Proc keyword. The ulibrary.ini file contains the topic to context ID mappings.

When used with the /topic or /keyword switches, the help statement starts a native help engine to display the specified information. On Windows platforms, the native help system is assumed to be WinHelp.

When used without a switch or with /noborders, the help statement displaus the specified Uniface help text in an overlay help form (USYS:USYSTXT) available with Uniface. The focus stays with the help window until the user uses either ^QUIT or ^ACCEPT or clicks the button on the USYS:USYSTXT form. At that point, control of the application is returned to the statement following the help statement. 

## Help on Windows

The Microsoft Compressed HTML Help (.chm) can be displayed using the help/id Proc command to start the Microsoft HTML Help Viewer (hh.exe) with the specified numeric ID. 

Microsoft also provides an SDK that enables you to integrate the help more closely into your application. For more information, see msdn.microsoft.com/en-us/library/ms670169.aspx.

The WinHelp format (.hlp) can be called using the help/topic and help/keyword  Proc statements. Although it is an older format, you can download the Windows Help executable for more supported Windows versions from Microsoft Support (support.microsoft.com/kb/917607).

## Example: Calling Native Help 

The following example starts the native help engine and displays the index from the help file identified by the logical name MYHELP: 

    ; trigger: Help
    help/topic " ", "myhelp"
    if ($status < 0)
        message "Unable to show help index: %%$status"
    endif
    end ; end trigger

## Example: Calling Uniface Help Message

The following example displays the help text or message identified by HELPTEXT. The example assumes that the appropriate $language and $variation settings are used. 

    ; trigger: Help
    help/noborder $text(HELPTEXT), 3,4,7,23

**Related Information**  

Online Help for Uniface Applications

Implementing Online Help

[$text](text.md "Return the text of a message or help text.")

Help (Entity)

[Help (Field)](Help2.md "Location for reacting to user's request for online help, field level.")