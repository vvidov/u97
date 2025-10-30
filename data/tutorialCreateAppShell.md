[📋 Table of Contents](../toc.md)

---

# Create a Startup Shell 

In this step we create a startup shell (SALES_APP) that activates SALES_ORDER form.

  1. Create a startup shell called SALES_APP.

     1. From the Start Page, click the Startup Shell link (or choose Editors ► Startup Shell).

![Link to start eh Startup Shell Editor](../images/apShellEdLink.png)

     2. Enter SALES_APP in the Shell Name field.

![Open Startup Shell: SALES_APP](../images/defineStartupShell.png)

     3. Click OK.

When prompted whether to create the shell, click Yes.

The new startup shell is opened in the Startup Shell Editor.

  2. In the Title Bar Text field, enter a title to be used in the title bar of the application window. 

Optionally, add a description.

![Define Startup Shell Properties form](../images/DeficeAppShell.png)

  3. Add Proc code to activate the SALES_ORDER form.

     1. Click Triggers to start the Trigger Editor.

     2. Select the Application Execute trigger and enter the following Proc code: 
            
            activate "SALES_ORDER"

This code activates the SALES_ORDER form as soon as the application starts.

![Proc in the Application Execut trigger of SALES_APP startup shell](../images/appExecTrigger.png)
     3. Click the Save icon  ![Save icon](../images/saveIcon.png) to save the code, then close the Trigger Editor.

  4. From the menu, choose File ► Compile to compile the startup shell SALES_APP.

  5. Optionally, choose File ► Create Shortcut to add a shortcut to this startup shell on the Start Page.

  6. Click OK to close the Startup Shell Editor and return to the Start Page.

**Previous topic:** Refine the User Interface

**Next topic:** Deploy the Application

**Related Information**  

[Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")