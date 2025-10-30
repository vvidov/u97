[📋 Table of Contents](../toc.md)

---

# Defining Libraries and Global Objects

Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on. 

**About Libraries and Global Objects**

  * Libraries
  * Defining and Using Libraries
  * Global Objects

|  **Global Objects for General Use**

  * Messages and Help Texts
  * Global Proc
  * Include Proc
  * Glyphs
  * Global Constants
  * Global Variables

---|---  
**Objects for Desktop Applications**

  * Menu Objects
  * Panels
  * Drag and Drop Formats
  * Language Setups
  * Keyboard Translation Tables
  * Device Translation Tables

|  **Proc and Configuration Settings**

  * [$variation](variation.md "Return or set the name of the library to use for the application or component.")
  * $VARIATION
  * [$language](language.md "Return or set the current language code.")
  * $LANGUAGE

**Subtopics**

  * Libraries  
Libraries are named collections of objects. Most of the objects that a library contains are globally accessible at runtime and are therefore known as global objects. However, a library can also contain include Proc, which are fragments of Proc code that can be injected into Proc during compilation. 
  * Global Objects  
A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.
  * Messages and Help Texts  
Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text. 
  * Counters  
Counters are variables used by numgen and numget Proc statements to generate unique sequential numbers