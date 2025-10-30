[📋 Table of Contents](../toc.md)

---

# Inheritance from Libraries

Components and component templates can specify a library to be used for global objects, including global Proc entries, variables, and constants. Uniface has a standard library (SYSTEM_LIBRARY) that is automatically inherited by user-defined libraries. 

Uniface applies overlay inheritance to the constants. Constants defined in the system library are combined with constants in the user-defined library, and these are combined with constants defined in the component. This results in a set of constants that is the sum of all definitions. If the same constant is defines in more than one place, the constant defined at the lowest level is used. Thus constants in the component take precedence over those in the application library, and these take precedence over those defined in the system library.