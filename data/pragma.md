[📋 Table of Contents](../toc.md)

---

# pragma

Interpret profile characters in the Proc module as 'maybe' characters. 

pragma v5profile | v6profile

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

![Note icon](../images/note_icon.gif)Note: The pragmacommand provides support for an obsolete feature which has been superceded by C call-out. For more information, see [Call-Out to 3GL](Call_out_to_3GL_Intro.md "You can call out to 3GL functions from Proc using the activate statement. The 3GL functions called could be your own functions, functions in existing libraries \(legacy code\), or even functions in operating system libraries.").

The pragma v5profile statement maintains compatibility for profile characters used in constant strings handled by 3GL (executed via the perform statement) and with the following Proc statements: 

  * Target=Expression (that is, all assignment operations) 
  * if
  * lookup
  * macro
  * read
  * reload
  * scan
  * selectdb
  * repeat/until
  * while/endwhile

When upgrading from Uniface V5, the upgrade procedure inserts a pragma v5profile statement in every Proc module it finds. In general, this insures that, after upgrading, Uniface behaves in the same way with each retrieve profile that contains "maybe" characters as it did in versions prior to V6.1. 

![Note icon](../images/note_icon.gif)Note:  For reasons of efficiency, if a Proc contains fewer than 128 characters and Uniface detects no constant string or profile character, the pragma v5profile statement is not added to your code. 

Prior to V6.1, Uniface interpreted any profile character as either profile or literal, depending on the context. Beginning with V6.1, such characters are interpreted as a maybe character if it occurs after the following Proc statement: 

     pragma v5profile

and before the following statement (if present): 

     pragma v6profile

Without the pragma v5profile statement, your Proc code behaves according to the default Uniface V6.1 behavior for profile characters. This is equivalent to the behavior requested by the pragma v6profile statement. 

When writing new Proc code, you are advised not to use the pragma statement. The pragma statement should be removed from upgraded Proc code and "maybe" characters replaced by GOLD profile characters as soon as it is practical. 

The following example causes all occurrences of the relevant entities to be retrieved where NAME begins with A. The pragma v5profile statement causes Uniface to interpret the asterisk (*) as a maybe character. 

     pragma v5profile
    read u_where (name = "A*")
    pragma v6profile

You should replace the asterisk with an explicit GOLD * profile character and delete the pragma v5profile statement. 

     read u_where (name = "A*")