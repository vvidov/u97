[📋 Table of Contents](../toc.md)

---

# Developing a Language-Specific Application

In a language specific Uniface, you can develop an application entirely in that language.

The Uniface Development Environment has an English user interface, even if you installed Uniface with a non-English character set. However, you can enter the non-English characters in labels, menu items, and so on to develop an application completely in that language.

The following illustrations show a Simplified Chinese Uniface application being developed and deployed:

Figure 1. Simplified Chinese Application in Development  
![Graphical content.](../images/development_in_Simplified_Chinese.jpg)

Figure 2. Deployed Simplified Chinese Application  
![Graphical content.](../images/deployment_in_Simplified_Chinese.jpg)

In a Uniface version installed with a specific character set, there are some restrictions on where the characters can be used.

In general, text that is visible to the user of your application can be in the specific language, for example, labels, menu items, ValRep lists of widgets, and so on.

Most object names can only use ASCII characters, for example, form names, template names, menu names, and so on. See [Restrictions on Use of Unicode and Installable Character Sets](Allowed_Character_Sets.md "Although Uniface supports Unicode and the installable character sets, there are restrictions in using them.") for details on where characters are allowed and where not.

**Subtopics**

  * [Character Set Packing Codes](Character_Set_Packing_Codes.md)  
The C packing code is used for characters in Uniface installable character sets.
  * Printing Character Sets  

  * [Bidirectional Character Sets](Bidirectional_character_sets.md)  
When using bidirectional character sets such as Arabic and Hebrew, the orientation of writing and displaying characters needs to be considered.