[📋 Table of Contents](../toc.md)

---

# Unifields

Unifields are field-level user interface elements that work identically in Windows and character mode. They are field representations, rather than widgets, and support only basic video attributes (bright, underline, inverse, and blink). They do not support proportional fonts or other properties. 

Unifields are most useful in the following circumstances:

  * In character-mode applications; they provide the only way to represent a field.

  * When a component has several hundred fields. In this case, Unifields can improve performance because they do not require Microsoft Windows resources. 

Many GOLD key combinations and text editing functions are recognized only in Unifields.

If you use split bars in a component with Unifields, it is possible to edit the Unifields, but layout changes made with the split bars are not applied to the Unifields.

## Supported Triggers in Character Mode

In character mode, edit boxes are mapped to Unifields. Unifields can activate the following triggers in character mode:

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * [Help (Field)](Help2.md "Location for reacting to user's request for online help, field level.")
  * [Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")
  * [Start Modification](StartModification.md "Location for handling the processing that should occur whenever a user starts to modifiy a field.")
  * Value Changed

## Unifields and Proc

The following functions are available only in Unifields:

  * [$char](char.md "In a unifield, return the Uniface character code for the key that activated a trigger.")
  * [$curline](curline.md "Return the line on which the cursor is positioned in the current field.")
  * [$curword](curword.md "Return the word on which the cursor is positioned in the current field.")

## Configuring Unifields

The following assignment settings can be used to configure the use of Unifields:

  * [$NO_UNIFIELDS](NO_UNIFIELDS.md "Replace all unifields with edit boxes.") replaces all Unifields with edit boxes. Use this assignment setting when using languages where characters are primarily read right to left, such as Hebrew or Arabic, or when using language-specific entries in Proc code.

  * [$PROFILE_VIDEO](PROFILE_VIDEO.md "Set the video attributes for profile characters in unifields.") sets the video attributes for profile characters that appear in Unifields. 

  * [$UNIFIELD_NO_CR_KTT](UNIFIELD_NOCR_KTT.md "Specify that the carriage return \(CR\) character in a multi-line Unifield does not go through the keyboard translation table.") specifies that the CR character (Enter key) does not go through the keyboard translation table. 

## Video Definitions

The following video attributes are available:

  * Unifields: Blink
  * Unifields: Bright
  * Unifields: Inverse
  * Unifields: Underline

![Note icon](../images/note_icon.gif)Note: In most graphical environments, Unifield video definitions can produce unpredictable results. 

**Related Information**  

[Gold and Super Key Combinations](GOLD_and_SUPER_key_combinations_IS.md "Gold and Super key combinations are defined with ^GOLD_BASE_SET. By default, these key combinations are available in all keyboard translation tables in the USYS library that support a Gold key.")