[📋 Table of Contents](../toc.md)

---

# Define Help Text

Create help texts for the Uniface application. 

Help texts usually consist of blocks of text that are displayed in a help window, providing information about the application.

The help texts must have a unique name; they cannot use the same name as a message. 

Help texts can be accessed with the help Proc statement and the $text Proc function. New and updated help texts are automatically compiled when you save them. 

## Fields

  * [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Language](globObjLanguage.md "Language code for the global object with which you are working.")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Text](UHELPTEXT_HelpText.md "Help text displayed when a user activates the field-level help trigger at run time.")

  * [Left](UHPOS_Left.md "Number of lines from the left of the screen or application window, if smaller."), [Width](UHSIZ_Width.md "Width of the help text window expressed as the number of visible columns. This can be less than the total text width."), Top, Height

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

## How to

  * [Defining Messages and Help Texts](defineMessagesAndHelpTexts.md "Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.")

  * [Implementing Online Help](implementingOnlineHelp.md "How you call online help from Uniface depends on the format of the help file.")

**Related Information**  

[Online Help for Uniface Applications](Online_help_support_in_UNIFACE.md "Uniface enables you to retrieve and display help topics, either using the native help system or Uniface help texts.")