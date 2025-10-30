[📋 Table of Contents](../toc.md)

---

# Help (Field)

Location for reacting to user's request for online help, field level. 

Characteristic | Description  
---|---  
Trigger abbreviation| HLPF  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The field-level Help trigger is activated by the structure editor function ^HELP. 

## Description

The presence of Proc code in the field-level Help trigger overrides the entity-level Help trigger for the current field. 

This trigger should be used for displaying help information. This is generally done with a message or help statement: 

  * message statement is used to display a single line of text. 

  * help/topic or help/keyword statement invokes a native GUI help engine to display help information for a topic or keyword. 

  * help statement is used to invoke a Uniface form in which the help message is displayed. 

With message or help to display a Uniface help text, it is recommended that you use the $text function to access text stored in UOBJ. This is more maintainable than hard-coding the text, and allows the developer to localize the software by changing the language used to retrieve the text. The following example displays the help message in the message database with an identifier of H_USERNAME: 

    ; trigger: Help (of USERNAME)
    help $text(H_USERNAME)

By defining this message for different languages in the message database, the developer can change the help displayed by defining a different language in the assignment file for the application. For example, the following assignment file settings cause help text to be displayed in Dutch: 

    $LANGUAGE = NL
    $VARIATION = TECH_PUBS

The following assignment file settings cause help text to be displayed in American English: 

    $LANGUAGE = USA
    $VARIATION = TECH_PUBS

This assumes that the application does not set the $language or $variation functions, and that help text has been defined in both Dutch and American English. 

You may find that it helps to define the help text when you define the fields in the model definition. It is a good way of highlighting any application model problemsif you cannot write the help text for a field, you probably do not understand what it is for. It is also easier to define the code for the Help trigger once, in the model definition, rather than every time it is painted on a form. You can always override the model definition with a form variation. 

If you use a help message naming convention of FieldName_HLP, you can use the following Proc statement in the model definition for the field: 

    help $text("%%$fieldname%%%%_HLP")

This Proc statement can even go in the entity-level Help trigger. You can override it with a model definition for a particular field if you require it. 

You can even put this in the default Proc code for the Help trigger. 

**Related Information**  

Help (Entity)

Implementing Online Help