[📋 Table of Contents](../toc.md)

---

# Defining Logical Widgets

A logical widget references a physical widget and optionally sets the values of some of its properties. Logical widgets are defined in the application .ini file.

  1. In the application .ini file, change the logical name of an existing widget definition, or make a copy of one. 

     * Maximum length: 16 characters 

     * Valid characters: A-Z, 0-9

     * First character must be a letter (A-Z) 

     * Uniface reserved words are not allowed 

     * Do not use widget names that begin with IDF. These are reserved for internal use. 

     * Do not use a name that is the same as a physical widgets (and do not add a custom physical widget using the same name as any existing logical widget) 

     * Avoid names starting with the letter U to prevent conflicts with Uniface objects 

  2. Modify the new widgets properties as desired.

For example, to create a nonstandard check box, you can copy the existing check box definition, change its logical name to MyCheckBox and modify its properties.

**Related Information**  

Logical and Physical Widgets

usys.ini