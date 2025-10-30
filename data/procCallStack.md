[📋 Table of Contents](../toc.md)

---

# Proc Call Stack

When Proc modules are called or activated at runtime, the call is added to the Proc call stack. You can view the call stack using the Uniface Debugger. 

When a module is called recursively, a level of Proc nesting is added to the call stack. Too many levels of nesting cause Uniface to issue a fatal error message (9033 "Runtime error: Proc stack overflow"). 

The maximum number of levels depends on the type of Proc module, but a nested Proc stack of 100 is considered very large.