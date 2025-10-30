[📋 Table of Contents](../toc.md)

---

# Libraries

Libraries are named collections of objects. Most of the objects that a library contains are globally accessible at runtime and are therefore known as global objects. However, a library can also contain include Proc, which are fragments of Proc code that can be injected into Proc during compilation. 

Some global objects, such as menus and panels, are only suitable for use with client/server (desktop) applications. Other global objects, such as messages and global Proc, can be used with all types of applications.

A library can contain a variety of different types of object, so a single library can contain all the global objects required by an application. 

Objects such as menus and messages are language-specific. For this reason, libraries are identified by both name and language. At runtime, Uniface will automatically choose the library to use based on the language specified in the configuration file. It is also possible to dynamically change the library or language using Proc. In both the configuration file and Proc, you can identify the name of the library to use by specifying $variation, and the language with $language.

The libraries can be compiled to files on the file system, put into Uniface archive files (.uar) for standardized deployment, or put into dynamic object libraries (*.dol files) for classic deployment. These files can be copied to any server or client machine that requires it. UAR and DOL files provide fast performance and make it easy to update existing applications with new or changed global objects. 

You can define libraries to organize global objects for different purposes. For example, you can create a library that contains the global objects required by a single component or group of components, or you can define a single library that contains all the application's global objects. You can define a library called SYSTEM_LIBRARY for objects that you want to make available to all your Uniface applications. This is a pre-defined library name that Uniface automatically looks for if no other library is found.

When defining libraries, you will notice that there is always one library already available. The USYS library contains global objects required by Uniface itself. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use the USYS library for your own global objects. 

**Subtopics**

  * Inheritance from Libraries  
Components and component templates can specify a library to be used for global objects, including global Proc entries, variables, and constants. Uniface has a standard library (SYSTEM_LIBRARY) that is automatically inherited by user-defined libraries. 
  * [Defining and Using Libraries](definingAndUsingLibraries.md)  
Libraries can be referenced in Proc and via the application's assignment file, enabling you to control library use both in the application code and at deployment. This enables you to provide a group of users with a specific definition, or influence what kind of glyph is displayed on a form, without modifying the application.

**Related Information**  

[Defining and Using Libraries](definingAndUsingLibraries.md "Libraries can be referenced in Proc and via the application's assignment file, enabling you to control library use both in the application code and at deployment. This enables you to provide a group of users with a specific definition, or influence what kind of glyph is displayed on a form, without modifying the application.")

[Global Objects](globalObjects.md "A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.")

$VARIATION

[$variation](variation.md "Return or set the name of the library to use for the application or component.")

[$LANGUAGE](LANGUAGE.md "Assign the language for global objects.")

[$language](language.md "Return or set the current language code.")