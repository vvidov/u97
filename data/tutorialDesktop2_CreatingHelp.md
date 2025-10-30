[📋 Table of Contents](../toc.md)

---

# Create a Help File and SALES_ABOUT Form

In this step, we create an HTML help page and a form to display version information about the application. These are called from the Help menu options we created in the previous step.

  1. Create an HTML help file:

     1. Using a text editor, create a file called sales_help.html.

Copy the following to sales_help.html just for the testing.

            <html>
            <head>
              <title>Sales Order Application</title>
            </head>
            <body>
              <h2>Sales Order Application</h2>
              <p>Use this application to create orders for flowering bulbs and perenniel plants.</p>
              <br/>
              <br/>
              <br/>
              <p><font size="2">Powered by Uniface.</font></p>
            </body>
            </html>

     2. Copy sales_help.html into the UnifaceInstallationDirectory\common\doc\help directory. 

  2. Create a SALES_ABOUT form:

     1. Create a new form and name it SALES_ABOUT.

     2. Choose Go To ► Form Properties, set the following properties, then click OK:

        * Title: `About the Sales Order Application`
        * Width: `40`
        * Depth: `10`

![Form Properties for SALES_ABOUT form](../images/defineSalesAboutFrmProps.png)

     3. Choose Go To ► Window Properties, set the following properties, then click OK.

Set these properties:

        * Caption
        * No Form Scrollbars

Clear these properties:

        * System Menu
        * Iconize
        * Maximize
        * Close
        * Resizable

![Window Properties for SALES_ABOUT form](../images/windowPropsAboutApp.png)

  3. Create an entity called HELPTEXT.

     1. Select the Entity icon from the Tool Palette and drag the cursor on the Layout Editor to draw an entity.

     2. Rename the painted entity to HELPTEXT.

  4. Add text to the form. 

     1. Create a label with the with the following text:
            
            The Sales Order Application was built in Uniface using tutorials.
            Version 1.

     2. Adjust the label size to display the text.

     3. Right-click the label, choose Label ► Horizontal Alignment ► Center to center the text.

![SALES_ABOUT form component](../images/defineSalesAboutFrm.png)

  5. Create a command button called OK_BTN, with the following properties and Proc code.

Name |  OK_BTN   
---|---  
Initial Value |  OK  
<Detail> trigger | 
         
         exit  
  
  6. Compile and test the SALES_ABOUT form.

![Running SALES_ABOUT form](../images/sales_aboutForm.png)

Notice that there are no Minimize, Maximize, or Close buttons in the title bar, and you cannot resize the form.

  7. Optionally, choose File ► Create Shortcut to add a shortcut to this form on the Start Page.

**Previous topic:** [Create a Library and Menus](tutorialDesktop2_CreateLibraryAndMenus.md "In this step, we will create a menu bar with three drop-down menus \(File, Edit, and Help\). Menus, like other global objects, are stored in a library, which we need to define first.")

**Next topic:** [Add the Menu Bar to the Form and Application](tutorialDesktop2_Add_MenuBar.md "In this step, we will edit the form and application definitions to use the menus we have previously defined.")

**Related Information**  

[Labels](LABELS.md "Labels are development objects that contain text that appears on a presentation component.")