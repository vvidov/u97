[📋 Table of Contents](../toc.md)

---

# Uniface Support for Unicode and Other Character Sets

A Uniface installation simultaneously supports at least two character sets: Unicode and the installed character set. Characters are encoded in Unicode when displayed in a GUI platform or when passed to a Unicode-based component, such as Web services. Characters are encoded in the installed character set when displayed in a character-mode user interface (CHUI), or when passed to a non-Unicode-based component, such as C.

Figure 1. Uniface Supports Unicode and Other Character Sets  

![Graphical content.](../images/uniface_support_unicode.jpg)

  1. Uniface communicates with non-Unicode based components by mapping between UTF-8 and the character set specified in $SYS_CHARSET.

  2. In Microsoft Windows GUI environment, the contents of String fields are displayed and entered by mapping between UTF-8 and UTF-16 via an algorithm. If the packing code is C, the field's entity character set is used for the field validation.

  3. In the Chui environment, the contents of String fields are handled by mapping between UTF-8 and the character set specified in $SYS_CHARSET.

  4. Uniface communicates with Unicode-based components by mapping between UTF-8 and any other UTF formats via algorithms.

  5. Data in String fields with C packing code are stored in and retrieved from databases by mapping between UTF-8 and the character set specified in $DEF_CHARSET or the entity character set if it is specified.

  6. Data in string fields with W packing code are stored in and retrieved from databases by mapping between UTF-8 and the UTF format used in the database via an algorithm.

  7. If $META_IN_TRX=0 is specified in the .asn file, data in String fields with U* packing code are stored in databases as XML format. Therefore, such fields can be used to hold Unicode characters. If $META_IN_TRX=1, they are stored in TRX format. 

![Note icon](../images/note_icon.gif)Note: The actual mapping between UTF-8 and other character sets is via Uniface's meta character set. Namely: $SYS_CHARSET/$DEF_CHARSET↔meta character set ↔UTF-8, unless $DEF_CHARSET=UTF-8.

Actually, a Uniface installation can simultaneously support many character sets. In addition to Unicode and the installed character set, you can assign $DEF_CHARSET a character set different from $SYS_CHARSET, or select another different character set for an entity via the Character Set property of the entity interface. Normally, you do not do this unless there is a good reason. 

**Related Information**  

[$SYS_CHARSET](SYS_CHARSET.md "Specify the character set used for communication with the operating system and for communication between Uniface and non-Uniface components, if they are not Unicode-based.")

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")

[$META_IN_TRX](META_IN_TRX.md "Set the data storage format of String fields with the U* packing code to XML or TRX.")