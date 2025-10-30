[📋 Table of Contents](../toc.md)

---

# Generate and View Proc Listings

You can configure Uniface to generate Proc listings by setting Preferences in the Development Environment, setting the $LISTING_LEVEL assignment setting, or using the /lis command line switch. 

  * To set the default compile behavior, set the $LISTING_LEVEL assignment setting in the idf.asn file. 

For example:
        
        [SETTINGS]
        $LISTING_LEVEL = 2

  * To set the compile behavior in the Development Environment: 

    1. Choose Utilities ► Preferences ► Component Editor to display the Component Editor Preferences dialog. 

    2. Alternatively, in the Component Editor itself, choose File ► Editor Setup to display the Editor Setup dialog.

![Note icon](../images/note_icon.gif)Note: If the values set in Component Editor Preferences do not match those set in the Editor Setup, you are asked if you want to copy the Editor Setup values to the Component Editor Preferences.

    3. Set the Generate Proc Listing compile option to Type 1 Listing (exclude precompiler directives) or Type 2 Listing (include precompiler directives).

Now each time a component, menu, or global Proc is compiled, a Proc listing with the name ObjectName.XXXLST is generated.

  * To manually generate Proc listings, use the /lis subswitch when compiling components from the command line. This overrides the assignment file and preferences.

For example, the following command compiles all forms and generates a Type 2 Proc listing for each of them, and including information messages:
        
        idf /frm /lis=2 /inf

  * To view a Proc listing, you can:

    * Choose View ► View Listing to display the Proc listing for the most recently compiled component.

    * Use a text editor to open the desired listing file.

**Related Information**  

/lis

[$LISTING_LEVEL](LISTINGLEVEL.md "Produce compile listings of Proc modules.")

Generate Info Messages