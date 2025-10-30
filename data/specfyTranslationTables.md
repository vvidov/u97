[📋 Table of Contents](../toc.md)

---

# Specify the Translation Tables to Use

You can use assignment settings to specify the translation tables to be used.

  1. For device translation tables, set the [$DISPLAY](DISPLAY.md "Specify a translation table for display in character-based user interface \(CHUI\).") assignment setting to the display device you want to use. 

  2. For keyboard translation tables, set the [$KEYBOARD](KEYBOARD.md "Specify a translation table for input characters.") assignment setting the appropriate table name.

  3. If you are not using a translation table from the USYS library, use $VARIATION to specify the library containing the device translation table you want to use. 

  4. If the defined device translation table cannot be found.Use the [$DEFAULT_TERM](DEFAULT_TERM.md "Set the default keyboard and display table name.") assignment setting to determine the default terminal setting to be used 

The following illustration shows how the value of $VARIATION causes a Uniface application to use a different device translation table. This is because the device translation table (VT200) has the same name in two libraries. For example, the ACCOUNTS version of the VT200 table uses an 80-column screen and the DEVELOP version uses a 132-column screen. However, it is usually better to use the same library and a different display. 

Figure 1. Using $VARIATION  
![Using $VARIATION](../images/image20.jpg)

In the following illustration, the library is the same, but $DISPLAY is used to select the device. Note that $DISPLAY only contains the name of the device translation table, not the library. 

Figure 2. Using $DISPLAY  
![Using $DISPLAY](../images/image31.jpg)

**Related Information**  

Translation Tables