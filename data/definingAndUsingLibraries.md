[📋 Table of Contents](../toc.md)

---

# Defining and Using Libraries

Libraries can be referenced in Proc and via the application's assignment file, enabling you to control library use both in the application code and at deployment. This enables you to provide a group of users with a specific definition, or influence what kind of glyph is displayed on a form, without modifying the application.

  1. To define a library:

     1. Choose Editors ► Library ► Properties and click New. 

     2. Enter a Library Name and Description.

If the library is for use by all your Uniface applications, give it the name SYSTEM_LIBRARY. Otherwise, give it a name that is appropriate to its context.

Do not give it the name USYS, as this library already exists and is used by Uniface itself. When a new version or release of Uniface is installed, all previously existing global objects in the USYS library are deleted and replaced by new ones. 

  2. To set the default project library:

     1. Choose Utilities ► Preferences ► General. 

     1. In the Project Defaults section for Library, enter the name of the library you want to use as the default in the Uniface Development Enivornment.

  3. To set the runtime library, you can:

     * Set the $variation Proc function in the the Execute trigger of a component to determine the library of global objects Uniface uses at run time. 

     * Set the $VARIATION setting in your assignment file.

Uniface searches for global objects in the library set by $variation from either UOBJ or uobj.dol (depending on your assignment file setting). 

**Related Information**  

Global Objects