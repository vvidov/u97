[📋 Table of Contents](../toc.md)

---

# Proc Listings

A Proc listing is an ASCII file containing a concatenated list of all the compiled Proc in a component, startup shell, menu, or global Proc. Separate Proc listings are generated for Proc in entity collection and entity occurrence triggers.

The contents of Proc listings are determined by the listing level, which determines whether precompiler information is included, and the Generate Info Messages property. Setting Generate Info Messages adds info, warning, and error messages to the Proc listing, as well as other information, depending on the Proc listing level. 

Proc listings are automatically generated only if you have configured Uniface to do. You can do one of the following:

  * Set the [$LISTING_LEVEL](LISTINGLEVEL.md "Produce compile listings of Proc modules.") assignment setting. 

  * Set the Component Editor preference Generate Proc Listing to Type 1 Listing or Type 2 Listing. 

Alternatively, you can use the /lis=Level command line switch to generate Proc listings, in combination with /inf to get additional information in the listing. For example, /frm /lis=1 /inf

## Output

Proc listings are generated in the working directory using the following naming convention:

ObjectName.XXXLIS

where XXX is the three-letter abbreviation for the object type. This can be: 

  * APSstartup shell

  * CPTcomponent

  * ECIentity collection interface

  * EOIentity occurrence interface

  * MENmenu

  * PRCglobal Proc

For menus and global proc the ObjectName includes the library and language as well. For example, UM1_START_MENU@UM_LIB@USA.MENLST. 

You can use the [FILES] section of the assignment file to direct these files to another directory. For example, to direct listings to a LST subdirectory:

    [FILES]
    *.apslst = lst\*.apslst
    *.cptlst = lst\*.cptlst
    *.menlst = lst\*.menlst
    *.prclst = lst\*.prclst

You can use the $ude operations exist, load, and delete to manipulate listings in Proc.

**Subtopics**

  * [Generate and View Proc Listings](generateAndViewProcListing.md)  
You can configure Uniface to generate Proc listings by setting Preferences in the Development Environment, setting the $LISTING_LEVEL assignment setting, or using the /lis command line switch. 

**Related Information**  

[$ude delete](ude_delete.md "Delete a symbol table or Proc listing, or a runtime object on the $RSO path.")

[$ude exist](ude_exist.md "Check whether a runtime object, symbol table, or Proc listing exists.")

[$ude load](ude_load.md "Load a symbol table or Proc listing from a file into a field or variable.")