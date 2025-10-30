[📋 Table of Contents](../toc.md)

---

# Defining and Using Language Setups

Language setups allow you to deploy a Uniface application in different languages.

You can use the standard language setups provided by Uniface, modify them, or define your own. Once defined, you can apply and use the language setups as the default for the project, in Proc, or in the assignment file. Any language setups you use must be be distributed with the application.

  * Load source definitions for standard language setups from usource.xml. 

Import the usource.xml, located in the uniface\misc directory of your Uniface installation. For example:

/cpy d:Uniface\uniface\misc\usource.xml

  * Define your own language setup.

    1. Create a library to contain the setup. See [Defining and Using Libraries](definingAndUsingLibraries.md "Libraries can be referenced in Proc and via the application's assignment file, enabling you to control library use both in the application code and at deployment. This enables you to provide a group of users with a specific definition, or influence what kind of glyph is displayed on a form, without modifying the application.").

    1. Set the current library to the one where you want to define your language definitions.

For example, choose Editors ► Library ► Messages and select the library you want to use.

Alternatively, choose Utilities ► Prefererences ► General and specify a different default Library.

    2. Choose Utilities ► Deployment ► Language Setups and select the type of language setup you want to define.

       * Date-time properties

       * Editor messages

       * Button Text

       * Toggle Symbols

       * Japanese Eras

    3. Select an existing language definition or define a new one. 

For example, to create a French language definition, enter FRA as the Name and click OK.

    4. In the resulting dialog, set the properties of the type of language setup. 

For help on specific properties, press F1.

  * Define a default language for the project.

    1. Choose Utilities ► Preferences ► General.

    1. In the Project Defaults section in the Language field, enter the language you want to use as the default.

  * Apply a language definition by setting the $language Proc function or the $LANGUAGE assignment setting to the desired language.

Setting $language in Proc overrides the $LANGUAGE assignment setting.

Setting the application language affects not only the language setups, but also global objects such as menus, glyphs, messages, and help texts.

  * Distribute a language setup:

    1. Export the language setup using the /lse command line switch.

    2. Import the file into UOBJ.TEXT in the destination Repository using the /cpy command line switch.

` /cpy /sup xml: `FileName, where FileName is the name of the file containing the new language setup.

    3. Compile the language setups using the /mes command line switch or choose File ► Compile.

**Related Information**  

$LANGUAGE

[$language](language.md "Return or set the current language code.")

/lse

[/cpy](cpy.md "Copy data from one DBMS to another.")

/mes