[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Default Behavior of String Data Type

The Special String data type for fields is discontinued in Uniface 9.1 because the String data type now offers the functionality of both Uniface 8 Strings and Special Strings. The default behavior of a Uniface 9 string field is different from that of a Uniface 8 string, so it is possible that your application might behave differently.

The following table summarizes the differences in default behavior between Uniface 8 String and Special String fields, and Uniface 9 String fields:

Feature | Uniface 8 String | Uniface 8 Special String | Uniface 9 String  
---|---|---|---  
Characters Allowed (field syntax) | MUL (font 0 and 1) | FUL (All fonts) | FUL (as defined with the $FULL_SYNTAX assignment setting). For more information, see [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).").  
Subfield separators | Not allowed | Allowed | Allowed  
Bold, Italic, and Underline for Unifields | Not allowed | Allowed | Allowed. Syntax definitions for Strings are YBLD, YITA, and YUND, by default  
Gold characters | Not allowed | Allowed | Allowed. Default syntax definition for Strings is YGLD  
The input mode when AUTOIMEOPEN=On in the INI file. | Direct input mode | Language-specific input mode | Language-specific input mode, unless NIME is specified in the field syntax property  
Multi-line behavior of fields painted with a height of 1 cell | Single-line | Multi-line | Single-line  
Multi-line behavior of fields painted with a height of 2 or more cells | Multi-line | Multi-line | Multi-line (no change)  
  
## IME (Input Method Editor)

![Note icon](../images/note_icon.gif)Note: This section is relevant only if IME is available on your system.

In Uniface 8, when AUTOIMEOPEN is _On_ , the language-specific input mode (such as Hiragana) in the IME is automatically started for Special Strings but not for Strings. In Uniface 9 it is started for Strings.

The AUTOIMEOPEN initialization setting affects all string fields in a Uniface application. You can use the new YIME or NIME field syntax properties to set the input mode for specific string fields. If present, the YIME and NIME properties override the AUTOIMEOPEN setting.

## Multi-Line With Height of 1 Cell

In Uniface 9 String fields that are painted with a height of 1 cell, carriage returns are no longer allowed . This changes the fields default behavior from multi-line to single-line, that is, with syntax NCR for Unifields, and the widget property Multiline set off for other text widgets.

You can override these defaultsto turn multi-line behavior back on:

  * For Unifields, set the field syntax definition to YCR (new).

  * For an EditBox or a RichEditBox, set the widget property MULTILINE to On and set the field syntax definition to YCR.

## New Shorthand Codes

The following new shorthand codes are available for Strings in Uniface 9:

  * YCRcarriage return allowed. The default syntax definition for fields with a height of one cell is carriage returns not allowed (NCR). To override this default, use YCR.

  * YGLDGold characters allowed (default). In Uniface 8, Gold characters could be stored only in Special Strings. To override this default, use NGLD.

  * YIMElanguage-specific input mode is automatically switched on when the string field has focus. For string fields, YIME is the default. 

  * NIMEdirect input mode is automatically switched on. For non-string fields, the default is NIME.

If YIME and NIME are not specified, the IME is started according to the AUTOIMEOPEN INI file setting. If YIME or NIME is specified, it overrides the AUTOIMEOPEN setting. (For more information, see [AutoImeOpen](AUTOIMEOPEN.md "Enable the Input Method Editor \(IME\) for string fields for which the input mode has not been explicitly defined \(by the field syntax YIME \(IME on\) or NIME \(IME off\)\).").).

![Note icon](../images/note_icon.gif)Note: The Uniface 8 setting AUTOIMECLOSE is obsolete in Uniface 9.

## Unchanged Behavior

After migration of a Uniface 8 application to Uniface 9, the following related functionality is unchanged:

  * The default syntax definition of originally String fields painted with a height of 1 cellwhere carriage returns were not allowed in Uniface 8, they are still not allowed in Uniface 9 (single-line) 

  * The default syntax definition of originally Special String fields (String in Uniface 9) painted with a height of 2 cell or morewhere carriage returns were allowed in Uniface 8, they are still allowed in Uniface 9 (multi-line)