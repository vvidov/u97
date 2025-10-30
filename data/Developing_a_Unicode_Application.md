[📋 Table of Contents](../toc.md)

---

# Unicode in Uniface Applications

Unicode characters can be used in fields, variables, parameters, and the user interface, but there are some restrictions.

In Uniface applications, Unicode characters can be used in: 

  * String data fields, variables, and parameters.

  * String literals in the user interface, such as labels, menu items, and form titles.

  * String parameters passed between the application and other components; for example, file I/O, or calling a WebService.

Uniface provides the W packing code for string fields to contain Unicode characters, and a Proc function $string to generate Unicode characters from their codes. 

There are some restrictions in using Unicode characters, especially in Uniface Development Environment.

  * The first 128 Unicode characters (the ASCII characters) can be used everywhere in Uniface as long as the name conventions are satisfied; for example, control characters cannot be part of the object's names. 

  * The remaining Unicode characters:

    * Are allowed in widgets, Unifields, initial values, and menu items. 

    * Are not allowed as object names; for example, form, template, entity names.

    * Are allowed when passing string parameters to a non-Uniface component, if the component is Unicode-based such as Java.

  * If you use non-ASCII characters in an assignment file, you need to save it in the Unicode (UTF-16 or UTF-8) encoding. 

For detailed information, see [Restrictions on Use of Unicode and Installable Character Sets](Allowed_Character_Sets.md "Although Uniface supports Unicode and the installable character sets, there are restrictions in using them.").

**Subtopics**

  * Packing Codes for Unicode  
By default, the W packing code is for Unicode characters. The U* packing code can also be used for holding Unicode characters. If the entity character set is Unicode, the C packing code can also be used for Unicode characters.
  * Entering Unicode  
Western characters can be entered using a standard Western keyboard. Other characters can be entered using the Input Method Editor (IME). You can also copy the character and paste it into a field, or use the Proc function $string to generate the character.
  * Unicode-Related Settings and Proc Instructions  
Assignment settings and Proc instructions influence the use of Unicode in your applications.
  * Displaying Unicode Characters  
Unicode characters can be displayed only on GUI platforms. The GUI deployment environment needs to have the correct Unicode font to display the Unicode characters.
  * Printing Unicode  
If a Uniface report or form contains non-ASCII Unicode characters, use enhanced printing to print it.

**Related Information**  

Unicode Compatibility Issues