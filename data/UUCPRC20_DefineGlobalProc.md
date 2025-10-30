[📋 Table of Contents](../toc.md)

---

# Define Global Proc

Define Proc entries that are available to all applications that use the library.

Reference a global Proc entry with the call Proc statement from any trigger. 

A new or updated global Proc is automatically compiled when it is stored. If Uniface detects errors in the code, you must correct the error or comment out the incorrect code. 

## Fields

  * Proc [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * DetailsProc code for the global Proc module that you are defining. 

**Related Information**  

[Global Proc](GlobalProcScript.md "Global Proc modules provide common functionality that can be invoked from any application component at runtime.")