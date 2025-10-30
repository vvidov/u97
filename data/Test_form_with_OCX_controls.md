[📋 Table of Contents](../toc.md)

---

# Test Form Components Containing OCX Controls

Form components using an OCX cannot be tested within the Uniface UDE because the tested component, and therefore the OCX control, maintains the behavior of the UDE rather than your application. This means that the OCX is loaded in a type of development mode (ambient UserMode) that might have some restrictions for the OCX.

To test your component, do one of the following:

  * Start a separate Uniface Development Environment using the /tst command line switch and the OCX form name.

  * Start a Uniface Runtime Environment.

## What to Do Next

To control the ambient user mode for all OCXs in the application, set the UserMode setting in the .ini file. 

**Related Information**  

/tst