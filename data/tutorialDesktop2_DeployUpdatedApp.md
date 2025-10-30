[📋 Table of Contents](../toc.md)

---

# Deploy the Updated Application

To deploy your enhancements to the Sales Order Application, you need to update the deployment archive. In fact it is an even better idea to create a new UAR file and configure Uniface to use it first.

## Before You Begin

This tutorial, assumes that you created a deployment archive in the previous tutorial. For more information, see [Deploy the Application](tutorialDeployDesktopApp.md "In this tutorial, we create a Uniface deployment archive and a desktop shortcut to start the application."). 

  1. From the Start Page choose Go To ► Administration ► Deployment Archive and open the SALES archive definition.

  2. Add the new forms to the archive definition.

     1. Change the Selection Scope to Forms. 

     2. Select the SALES_ORDER form, click Add to Archive, and then click Close.

![Add all the SALES forms to the archive](../images/addNewFormsToArchive.png)

  3. In the same way, add the menus to the archive definition.

![Add menus to the archive definition](../images/addMenusToArchive.png)

  4. Add the help file to the archive definition.

![Addd the help file to the archive definition](../images/addHelpFileToDef.png)

  5. Update the [RESOURCES] section of the assignment file. For example:
         
         [RESOURCES]
         D:\Uniface\Uniface97\project\sales3.uar
         D:\Uniface\Uniface97\project\sales.uar

  6. Click the shortcut Sales Order App.

Notice the menu bar.

Click the button beside the date field to open the popup form and select a new date.

![SALES_APP showing Calendar](../images/testAppCalendar.png)

**Previous topic:** [Create a Form to Show a Calendar](tutorialDesktop2_CreatingCalendarPopup.md "In this step, we create a popup form that displays a calendar widget so that the user can select a date instead of typing one in.")

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")