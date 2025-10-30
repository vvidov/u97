[📋 Table of Contents](../toc.md)

---

# Online Help for Uniface Applications

Uniface enables you to retrieve and display help topics, either using the native help system or Uniface help texts.

The preferred approach for most applications is to use the native help system, which enables you to develop online help independently of Uniface and provides a user experience that is consistent with other products. The other approach is to define help texts in Uniface. 

To retrieve and display Uniface help texts, you can use the help Proc command. This command can also be used to display native help if it is in the form of HTML pages or Microsoft WinHelp help files. As long as the appropriate help files exist and Uniface can locate them, any Uniface application running on this platform can retrieve and display the appropriate help topics. 

Uniface needs to know the topic name, the logical filename where it is located (if applicable), and the location of the help file. Logical file names are mapped to actual help files using .ini file settings. This is how Uniface hides the actual help file name and keeps the application code platform-independent. Another .ini file setting is used to specify the location of the help files. 

The Help trigger can be used to display help that is appropriate to the current context. It is activated by the ^HELP structure editor function (by default, F1 on Windows platforms) and is available for fields and entities. 

## Help on Windows

The Microsoft Compressed HTML Help (.chm) can be displayed using the help/id Proc command to start the Microsoft HTML Help Viewer (hh.exe) with the specified numeric ID. 

Microsoft also provides an SDK that enables you to integrate the help more closely into your application. For more information, see msdn.microsoft.com/en-us/library/ms670169.aspx.

The WinHelp format (.hlp) can be called using the help/topic and help/keyword  Proc statements. Although it is an older format, you can download the Windows Help executable for more supported Windows versions from Microsoft Support (support.microsoft.com/kb/917607).

**Subtopics**

  * [Implementing Online Help](implementingOnlineHelp.md)  
How you call online help from Uniface depends on the format of the help file. 
  * [Defining Keyboard Help Text](Defining_keyboard_help_text_IS.md)  
The keyboard help function (^KEY_HELP) looks for its text in a global message which has the same name as the current value of $KEYBOARD in the current library and language.

**Related Information**  

[Messages and Help Texts](messages_and_help_texts.md "Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text.")

[help](helpnative.md "Display help information, either a Uniface help message or information from the native help system \(HTML page or WinHelp\).")