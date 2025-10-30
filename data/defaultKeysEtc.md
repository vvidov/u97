[📋 Table of Contents](../toc.md)

---

# Function Keys, Shortcuts, and Wildcards

You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions. 

Functions keys and shortcuts are defined in the keyboard translation table and can be overridden by the definitions in your system's initialization file. Because the keys used to access specific functions can be changed, they are often referred to by logical names in the documentation.

## Function Keys and Shortcuts

For a complete list of the current keyboard definitions, choose Help ► Keyboard Help.

## Gold Key

The Gold key is a logical name for a keyboard key that is used as a prefix with other keys to invoke a variety of editing and formating functions. Uniface uses Gold key combinations for:

  * Entering profile characters (wildcards) prior to retrieving data: Gold ?, Gold*

  * Invoking structure editor functions, such as Gold S to invoke the ^Store function

  * Entering Uniface list separators, such as Gold ; and Gold !

The Gold key is mapped to: 

  * The plus (`[+]`) key on the numeric keypad on Microsoft Windows.

  * The `[Ctrl]`+`[Shift]`+`[F1]`, which is useful on laptops without a numeric keyboard, or on Mac keyboards running Windows.

  * For some structure editor functions, to the `[Ctrl]` key. For example, to activate the ^Retrieve structure editor function, press `[Ctrl]`+`[R]`.

In the documentation, list separators consist of a Gold key combinations are represented in code with an underline. For example, in an associated list, Gold ; separated list:

     apples;oranges;pears

## Wildcards and Search Profile Characters

To retrieve or specify only selected data, you can use wildcards and other profile characters. Valid Uniface profile characters are the Gold key plus: *, ?, =, >, <, !, &, and |. 

In web applications, use the backslash instead of Gold.

Table 1. Profile characters Character  |  Meaning   
---|---  
GOLD *  |  Match 0 through n characters of a string, whether they are printable or not. Cannot be used to match numeric values.   
GOLD ?  |  Match any single character in a string, whether it is printable or not. Cannot be used to match numeric values.   
GOLD =  |  Equals (if used without a qualifier: "is null").   
GOLD < |  Less than   
GOLD > |  Greater than   
GOLD !  |  Logical NOT   
GOLD & |  Logical AND   
GOLD |  GOLD ; |  Logical OR  ![Note icon](../images/note_icon.gif)Note: When GOLD ; is used as a profile character, it is treated as a logical OR, not as a list separator.   

**Related Information**  

Gold and Super Key Combinations

Profile Characters in Web Applications