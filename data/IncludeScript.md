[📋 Table of Contents](../toc.md)

---

#  Include Proc 

Include Procs are named fragments of Proc that are copied into other Proc during compilation, at the point where they are referenced. 

They enable you to define generic code and definitions in one place, which can help to make your application consistent and easier to maintain. Unlike Global Proc, they are resolved during compilation, not runtime.

To define Include Proc, choose Editors ► Library ► Include Procs.

To reference Include Proc modules, use the #include directive at the location where you want the Include Proc content inserted. 

For example, you can define an Include Proc entry that implements some default error handling. Assuming it is named ERROR_HANDLER in the the MY_INCL_LIB library, you can insert the statement #include MY_INCL_LIB:ERROR_HANDLER wherever this error handling code is needed, and the code is inserted at that point during compilation.

**Related Information**  

#include

#define

Proc Modules

[Global Proc](GlobalProcScript.md "Global Proc modules provide common functionality that can be invoked from any application component at runtime.")