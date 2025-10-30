[📋 Table of Contents](../toc.md)

---

# Messages and Help Texts

Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text. 

For example, message texts can be used to define labels, messages, prompts, and any other text that appears on the user interface. Help texts usually consist of larger blocks of text that are displayed in a help window, providing information about the application.

The texts can be be referenced in Proc in any trigger at all levels using the $text Proc function..

Message and help texts belong to a specific language and make it possible to create a multilingual application. For example you can define message texts for entity fields in both French and English. By defining field labels with $text, the label displayed depends on the language setting in the assignment file.

![Note icon](../images/note_icon.gif)Note: Help texts can be used to define help for the application, but it is often preferable to create online help documentation in a format that is native to the system, such as HTML pages or Windows HTML Help. You can call such help using the help or spawn statements.

**Subtopics**

  * [Defining Messages and Help Texts](defineMessagesAndHelpTexts.md)  
Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.
  * Using Message and Help Texts  
Once defined, you reference messages and help texts using the $text and help Proc instructions.

**Related Information**  

[Defining Messages and Help Texts](defineMessagesAndHelpTexts.md "Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.")

Using Message and Help Texts