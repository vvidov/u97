[📋 Table of Contents](../toc.md)

---

# Search Order for Global Objects

Uniface searches for global objects in libraries. The libraries and the order in which they are searched depend on the type of global object.

Table 1. Search Paths for Global Objects. 

The number indicates the order in which Uniface searches the libraries for the specified type of object. When Uniface finds a match, it uses that object and stops searching.

Object  |  Component Library  |  Application Library  |  SYSTEM_LIBRARY  |  $VARIATION  |  USYS   
---|---|---|---|---|---  
If Defined  
Include Proc Note 1 |  1 |  |  2 |  |   
Global Proc Notes 1 and 2 |  1  |  2  |  3  |  |    
Global constants  |  1  |  |  2  |  |    
Global variables  |  3  |  2  |  1  |  |    
Menus and menu bars  |  3  |  |  |  1  |  2   
Messages  |  |  |  |  1  |  2   
Glyphs  |  |  |  |  1  |  2   
Help texts  |  |  |  |  1  |  2   
Panels  |  |  |  |  1  |  2   
  
Notes:

  1. When referencing include Proc or calling global Proc modules, it is possible to explicitly specify the library in which Proc is located, using the format Library::ProcName. In this case, Uniface always looks in the specified library first, and if the Proc cannot be found there, returns an error. For more information, see #include and [call](call.md "Execute the specified entry or global Proc.").

  2. When a global Proc contains a call to another global Proc, and the library is not specified, Uniface first looks for the called module in the calling global Proc itself, then in the same library as the calling global Proc. 

## Language Variations

The $LANGUAGE assignment setting defines the language used for the application session and $VARIATION specifies the library to be used. The language, in combination with the library selected, determines the global messages, help texts, menu bars, menus, panels, and glyphs that are used. 

The $language and $variation Proc statements can be used to override the assignment settings. 

The following table shows the order in which Uniface searches libraries for global objects when $LANGUAGE and $language specify the same language. If it cannot find the object in that language variation, it repeats the search for objects with language variation USA. The numbers indicate the order the library and language are searched.

Table 2. Order in Which Uniface Searches for Global Objects of a Specific Language Library  |  Language  |  Object   
---|---|---  
Menus  |  Menu bars  |  Messages  |  Glyphs  |  Panels  |  Help texts   
$VARIATION |  $LANGUAGE |  1  |  1  |  1  |  1  |  1  |  1   
USYS  |  $LANGUAGE |  2  |  2  |  2  |  2  |  2  |  2   
$VARIATION |  USA  |  3  |  3  |  3  |  3  |  3  |  3   
USYS  |  USA  |  4  |  4  |  4  |  4  |  4  |  4   
Component library  |  $LANGUAGE |  5  |  |  |  5  |  |    
Component library  |  USA  |  6  |  |  |  6  |  |    

**Related Information**  

[$LANGUAGE](LANGUAGE.md "Assign the language for global objects.")

[$language](language.md "Return or set the current language code.")

$VARIATION

[$variation](variation.md "Return or set the name of the library to use for the application or component.")