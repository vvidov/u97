[📋 Table of Contents](../toc.md)

---

# Define Global Variable

Define a variable that is available throughout the application. 

Global variables are temporary data storage areas with the name format $$VARIABLE. 

You define a global variable in a library. It is then available to all who have access to that library. Global variables are automatically compiled when you save them. 

![Note icon](../images/note_icon.gif)Note: Global variables of type handle cannot be used for accessing operations. Instead, use a component handle on a service.

## Menu Options

Table 1. Menu Options for Global Variables Menu Option  |  Action   
---|---  
File  ► Open  |  Open a new library   
File  ► Compile  |  Compile the current global variable   
File  ► Update UOBJ  |  Delete compiled objects in UOBJ   
Edit  ► New Variable  |  Create new instance of a global variable   
Edit  ► Duplicate Variable  |  Save copy of global variable under a different name.   
Edit  ► Delete Variable  |  Delete current instance of global variable.   
  
## Fields

  * Variable [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * Data Type

  * [Classification](UHINTERFACE_Classification.md "Interface definition for a component field, component variable, or operation parameter with Data Type Handle or XMLStream")

  * [Display Format](DisplayFormat.md "Depending on the Data Type, specify how data in the variable is displayed when it is used for string substitution.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

## How to

[Defining and Using Libraries](definingAndUsingLibraries.md "Libraries can be referenced in Proc and via the application's assignment file, enabling you to control library use both in the application code and at deployment. This enables you to provide a group of users with a specific definition, or influence what kind of glyph is displayed on a form, without modifying the application.")

**Related Information**  

Variables