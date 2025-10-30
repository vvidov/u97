[📋 Table of Contents](../toc.md)

---

# Uniface 9.2: Changes in Proc

New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.

Table 1. Changes in Proc  Proc |  Description  
---|---  
[$clock](clock.md "Return the system time or convert the argument to the Time data type.") and [$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.") |  When used without Source, these Proc functions are accurate to one hundredth of a second (1 tick). In Uniface 8 they were accurate to the second.  

**Related Information**  

Uniface 9.6: Changes in Proc

Uniface 9.5: Changes in Proc

Uniface 9.4: Changes in Proc

Uniface 9.3: Changes in Proc

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")