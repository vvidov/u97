[📋 Table of Contents](../toc.md)

---

# Define Message

Define messages or text strings that are available throughout the application. 

Message texts can be used to define labels, messages, prompts, and any other text that appears on the user interface.

The messages must have a unique name; they cannot use the same name as a help text. 

A message can be accessed with the Proc function $text. For example, this can be used in message and askmess statements to display messages to the user, or in labels for multi-lingual applications.

New and updated messages are automatically compiled when you save them. 

## Fields

  * [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Language](globObjLanguage.md "Language code for the global object with which you are working.")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Message Text](UTEXT_MessageText.md "Text of the current message.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

  * [Severity](UAUDIO_Severity.md "Severity level of the message.")

## How to

  * [Defining Messages and Help Texts](defineMessagesAndHelpTexts.md "Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.")

  * [Using Message and Help Texts](usingMessageAndHelpTexts.md "Once defined, you reference messages and help texts using the $text and help Proc instructions.")

**Related Information**  

[Messages and Help Texts](messages_and_help_texts.md "Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text.")