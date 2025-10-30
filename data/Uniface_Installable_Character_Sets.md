[📋 Table of Contents](../toc.md)

---

# Installable Character Sets

Character sets that conform to one of several characters encoding systems can be installed into Uniface applications.

Before Unicode was invented, there were many character-encoding systems to provide different character set standards. For example:

  * ISO (International Standard Organization) character sets

  * Code Pages (Microsoft character sets)

  * National standards, such as GB for Simplified Chinese character sets, Shift-JIS for Japanese character sets 

These standards specify both the available characters and the way they are encoded, so the terms _character set_ and _character encoding_ are often considered synonymous. It is possible to install one of these character sets into a language-specific Uniface application. They are therefore called installable character sets.

When installing Uniface, you can choose to install a language-appropriate character set such as Western European, Cyrillic, or Traditional Chinese. The actual character set installed depends on the platform, operating system, and language. 

Installable character sets can be either single-byte or double-byte. Single-byte character sets can be left-to-right, right-to-left, or bidirectional. 

**Subtopics**

  * [Types of Character Sets](Type_of_Character_Sets.md)  
The installable character sets can be either single-byte or double-byte. Single-byte character sets can be divided into left-to-right and right-to-left. 
  * [Uniface Mappings to Installable Character Sets](Installable_Character_Sets.md)  
During Uniface installation, it is possible to choose a character set that is appropriate for one or more languages. Thus Western European is appropriate for English, German, French and so on, and Cyrillic is appropriate for Slavic languages such as Russian. 
  * [Installing and Configuring Character Sets](Configuring_for_a_Character_Set.md)  
Uniface needs to be installed with the correct character set for a specific language and platform. Settings in the .ini and .asn determine which character sets are used. Some settings are common for all types of character sets. Others are for specific types of character sets.
  * [Developing a Language-Specific Application](Developing_a_Specific_language_application.md)  
In a language specific Uniface, you can develop an application entirely in that language.