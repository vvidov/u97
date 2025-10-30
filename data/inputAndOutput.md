[📋 Table of Contents](../toc.md)

---

# Character Sets

Uniface applications can run on many platforms and operating systems, each with their own input and output devices, and their own character sets. Internally, Uniface has its own function codes to define appearance and behavior, and it uses Unicode as its internal character set. 

To handle translation between the external character set and Uniface's internal character set, Uniface uses _meta character sets_ which are mapped to Unicode characters, and a _meta variant_ , which is an internal character set that is mapped to one or more external character sets.

**Subtopics**

  * Meta Variants  
A meta variant is an internal character set that is used to translate between Unicode and a supported external character set. 
  * [Meta Character Sets](Character_sets_IS.md)  
Meta character sets are used for translating installable character sets and defining translation tables. In earlier versions of Uniface, meta character sets were used as internal character sets instead of Unicode.