[📋 Table of Contents](../toc.md)

---

# $VARIATION

Assign library to be used when the application is started. 

$VARIATION {=} LibraryName

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$VARIATION determines the library that the application uses to find global objects (global Procs, translation tables, and so on). $VARIATION combines with $LANGUAGE to determine the messages, help texts, menu bars, menus, and glyphs that are used. 

When using this in conjunction with $KEYBOARD or $DISPLAY, the keyboard or device translation table loaded depends on the value of $VARIATION. 

You can use the Proc function $variation to test or to set the current library name. 

![Note icon](../images/note_icon.gif)Note:  The $VARIATION setting does not override the default library name specified in the form definition. 

    $VARIATION = MyApp

**Related Information**  

[$variation](variation.md "Return or set the name of the library to use for the application or component.")

[$LANGUAGE](LANGUAGE.md "Assign the language for global objects.")

[$KEYBOARD](KEYBOARD.md "Specify a translation table for input characters.")

[$DISPLAY](DISPLAY.md "Specify a translation table for display in character-based user interface \(CHUI\).")