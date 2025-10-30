[📋 Table of Contents](../toc.md)

---

# Add the Menu Bar to the Form and Application

In this step, we will edit the form and application definitions to use the menus we have previously defined. 

## Before You Begin

You must have created the menu bar and drop-down menus, as well as the SALES_ABOUT form and HTML file. For more information, see Create a Library and Menus and Create a Help File and SALES_ABOUT Form.

  1. Open the SALES_ORDER form.

Assuming you still have the SALES_ABOUT form open, choose File ► Open and select the SALES_ORDER form.

  2. Add the menu bar to the SALES_ORDER form:

     1. In the Structure, select SALES_ORDER, then choose Go To ► Component Properties.

     2. Enter `SALES_LIB` in the Library field and click OK.

![Component Properties for SALES_ORDER, with Library property set to SALES_LIB](../images/defineFormMenu.png)

     3. Choose Go To ► Form Properties.

     4. Enter SALES_MB in the Menu Bar field and click OK.

![Form properties for SALES_ORDER, showing Menu Bar property set to SALES_MB](../images/defineFormProperties.png)

     5. Compile and test the SALES_ORDER form.

The menu bar should now show the SALES_MB menu.

![Menu in SALES_ORDER form \(Test Mode\)](../images/testFormMenu.png)

  3. To add the menu bar to the application:

     1. Choose Editors ► Startup Shell and open the SALES_APP shell.

     2. Enter SALES_LIB in the Library field and SALES_MB in the Initial Menu Bar field.

![Startup Shell Properties, with Library set to SALES_LIB and Initial Menu Bar set to SALES_MB.](../images/defineShellMenu.png)

     3. Compile the SALES_APP startup shell. 

![Note icon](../images/note_icon.gif)Note: It is not possible to test the startup shell in test mode. You must run the startup shell using the Uniface executable. 

**Previous topic:** Create a Help File and SALES_ABOUT Form

**Next topic:** Create a Form to Show a Calendar