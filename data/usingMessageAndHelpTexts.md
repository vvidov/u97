[📋 Table of Contents](../toc.md)

---

# Using Message and Help Texts

Once defined, you reference messages and help texts using the $text and help Proc instructions.

  * To use messages and help texts:

    1. Use the $text function to reference a specified message or help text from all triggers except those used for reports and services.

Use the $textexist function to check if the specified message or help text exists before you try to reference it.

    2. Use the help Proc instruction from the Help trigger to call help text.

  * To use message texts as labels:

    1. Load text into a label to be displayed at run time. 

For example, specify $text(MessageName) as the label text. Do not use quotation marks ("") around MessageName.

    2. Load text into a field at run time. You would commonly fill boilerplate fields in the Execute trigger of a form by assigning the $text call to the field.

For example, FieldName.EntityName=$text(MessageName).

**Related Information**  

[Defining Messages and Help Texts](defineMessagesAndHelpTexts.md "Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.")

[$text](text.md "Return the text of a message or help text.")

[$textexist](textexist.md "Return an indication of whether the specified message or help text exists.")

[help](helpnative.md "Display help information, either a Uniface help message or information from the native help system \(HTML page or WinHelp\).")