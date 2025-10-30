[📋 Table of Contents](../toc.md)

---

# Documentation Conventions

The Uniface documentation employs a number of conventions for documenting the syntax and user interface of Uniface products.

## Syntax Descriptions

The following conventions are used in syntax descriptions, such as Proc statements and functions, configuration and assignment settings, API operations, and so on. 

Table 1. Syntax ConventionsConvention | Description | Used for  
---|---|---  
Exact String |  Information in monospace font must be provided as shown.  | Commands, options, switches  
VariableContent |  Information in italics must be replaced by actual data.  | Parameters, values, variables  
{ ... } |  Braces ( { } ) are used to show optional information.  | Optional arguments, parameters, options, values, or switches  
| |  Vertical bars ( | ) are used to separate a list of options where only one item can be entered.  | Mutually exclusive arguments, parameters, options, values, or switches  
; ! | Underlined punctuation in lists represents GOLD separators such as GOLD ; or GOLD ! | Strings containing lists and sublists  
  
For example, the following syntax description indicates that the rollback instruction can occur with no following arguments, or with either of the two optional arguments: 

rollback {"Connector" | "$Path"} 

According to this syntax description, the following forms of the rollback statement are allowed: 

    rollback
    rollback "SYB"
    rollback "$MYPATH"

## Typographic Conventions

Table 2. Typographic Conventions Convention |  Description |  Used for  
---|---|---  
Citation |  Italic font |  References to other documents.  
_Emphasis_ |  _Italic_ font |  Emphasizing or introducing a word.  
^FUNCTION |  Caret (^) preceding upper case word |  Names of structure editor functions, such as ^ADD_OCC   
Keystroke |  Keystrokes in bold. Keys that must be pressed sequentially have a space between them. Keys that must be pressed simultaneously have a + between them. |  Function keys, key combinations, such as F1 GOLD key combinations, such as GOLD R.  accelerator and access keys, such as Alt+F4  
Window  and Property names |  Bold font |  Names of windows, fields, and properties in the user interface.  
Values |  Monospace font |  Values of fields, variables, and properties  
Proc instructions, configuration settings |  Monospace  font |  Proc language instructions and APIs Assignment settings, initialization settings   
FilePath |  Monospace font |  Names of directories and files  
  
## Uppercase and Lowercase

Uniface Proc instructions, assignment and initialization settings, object names, and so on are case-insensitive. In general, the following conventions are observed in the documentation:

  * Assignment settings and assignment file sections are in uppercase. For example, $DEF_CHARSET in [SETTINGS]

  * Initialization settings are in mixed case and file sections in lowercase. For example AutoMaximize in the [upi] section

  * Proc functions, commands, and data types are lowercase. For example, $def_charset

In some cases, mixed case is used for readability. For example, $CurEntProperties