[📋 Table of Contents](../toc.md)

---

# Developing International Applications

Uniface supports Unicode and many other character sets, which makes it possible to develop international applications in different languages. It also enables you to take locale into account when displaying, sorting, and manipulating data, and to adjust times to the client time zone.

## Types of International Applications

You can make the following kinds of international applications in Uniface.

  * Multilingual applicationsa multilingual Uniface application runs in a Unicode environment. The application can display many different languages in one form and accept inputs from different languages into one field. 

A sample multilingual application (NlsMultilingual.zip) is available on uniface.info.

  * Specific language applicationsa national language application can be built directly in the languages platform. For example, you can build a Simplified Chinese application in a Simplified Chinese Microsoft Windows environment, or an Arabic application in an Arabic Windows environment. For more information, see [Developing a Language-Specific Application](Developing_a_Specific_language_application.md "In a language specific Uniface, you can develop an application entirely in that language.").

  * Generic language applicationsan application can be deployed in multiple language environments. Using Unifaces _language variation_ technique you can build a language-independent Uniface application can. When you deploy it in a specific language environment, its user interface appears in that language. For example, in a Cyrillic Windows environment, the application appears in Russian. If you deploy the same application in a Japanese Windows, it appears in Japanese. For more information, see [Defining Libraries and Global Objects](defingingLibrariesAndGlobalObjects_Intro.md "Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on.").

A sample generic language application (NlsGenericLanguage.zip) is available on uniface.info.

## Character Sets

Uniface supports multiple character sets for data entry and display in various languages, These can be divided into two categories:

  * Installable character setsduring Uniface installation, you select a character set in the Character set selection screen. These are the installable character sets. For more information, see Installable Character Sets.

  * UnicodeUniface's internal character set. For more information, see Uniface Support for Unicode.

## Language and Locale

Different languages and regions use different conventions when sorting and displaying data. For example, English speaking countries use the period as a decimal separator and the comma as 1000 delimiter (123,456.89), whereas many European countries do the reverse (123.456,89). The term _locale_ is commonly used to designate the combination of language and country or region, and the locale determines the default behavior for: 

  * Sorting data

  * Formatting numbers

  * Formatting date and time 

  * Formatting currency

  * Switching between uppercase and lowercase

  * Case-sensitive and case-insensitive pattern matching in strings

  * Setting the time zone 

Uniface enables you to control and configure the locale and associated behavior using Proc functions, assignment settings, and display formats. 

For more information, see Language and Locale.

## Overview

The documentation in this collection provides detailed information about Uniface-supported character sets and various issues related to developing international Uniface applications.

**Subtopics**

  * Uniface Support for Unicode  
Uniface supports Unicode in the user interface, database storage and retrieval, sorting, case conversion, and data exchange. Uniface uses Unicode UTF-8 encoding for as its internal character set.
  * Installable Character Sets  
Character sets that conform to one of several characters encoding systems can be installed into Uniface applications.
  * Language and Locale  
The language of an application is associated not only with a character set, but with regional conventions for sorting, for expressing numbers, currency, date and time, and so on. The combination of language and region is known as _locale_.
  * Time Zones  
When handling date and time data, Uniface assumes the date and time are given in the local time zone as defined on the system where processing occurs. You can override this assumption by explicitly defining external and/or internal time zones using Proc and assignment settings.