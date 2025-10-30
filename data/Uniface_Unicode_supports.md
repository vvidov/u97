[📋 Table of Contents](../toc.md)

---

# Uniface Support for Unicode

Uniface supports Unicode in the user interface, database storage and retrieval, sorting, case conversion, and data exchange. Uniface uses Unicode UTF-8 encoding for as its internal character set.

On GUI platforms, any Unicode characters can appear in the user interface, and be entered into String fields. On any Uniface-supported platform, Unicode characters can be stored in and retrieved from a Unicode-supported database, and exchanged with other Unicode-based components, such as Java and Unicode files.

Uniface also supports Unicode sorting, case conversion (sometimes known as bending), and normalization, making it possible to sort and search strings based on the current locale. For more information, see [Language and Locale](LanguageAndLocale.md "The language of an application is associated not only with a character set, but with regional conventions for sorting, for expressing numbers, currency, date and time, and so on. The combination of language and region is known as locale.")..

Uniface uses Unicode UTF-8 encoding for as its internal character set. However, Uniface does not provide the glyphs to display the characters, nor does it supply the tools to enter the characters. These are handled by Microsoft Windows. 

For data entry and display, Microsoft Windows must be configured to display and input the desired Unicode characters, and Uniface must be configured to use a Unicode Font for displaying Unicode characters.

To develop and deploy a Unicode application in Uniface, you need to understand the following:

  * The correct data type and packing code for storing Unicode characters

  * Where Unicode characters are allowed and where not 

  * Proc functions that can handle Unicode characters 

**Subtopics**

  * [Unicode](Unicode.md)  
Unicode is an industry standard designed to allow text and symbols from all languages to be consistently represented and manipulated by computers.
  * [Configuring for Unicode](Configuring_for_Unicode.md)  
To use Unicode in Uniface development and deployment, Unicode character fonts and input methods must be installed and Uniface must be correctly configured.
  * [Unicode in Uniface Applications](Developing_a_Unicode_Application.md)  
Unicode characters can be used in fields, variables, parameters, and the user interface, but there are some restrictions.
  * [Uniface Support for Unicode and Other Character Sets](Uniface_Support_for_Unicode_and_Other_Character.md)  
A Uniface installation simultaneously supports at least two character sets: Unicode and the installed character set. Characters are encoded in Unicode when displayed in a GUI platform or when passed to a Unicode-based component, such as Web services. Characters are encoded in the installed character set when displayed in a character-mode user interface (CHUI), or when passed to a non-Unicode-based component, such as C.
  * [Restrictions on Use of Unicode and Installable Character Sets](Allowed_Character_Sets.md)  
Although Uniface supports Unicode and the installable character sets, there are restrictions in using them.