[📋 Table of Contents](../toc.md)

---

#  Tutorial: Enhancing the Desktop Application

In this tutorial, you will add menus, a `popup calendar, and application help to the SALES_APP desktop application we created in the previous tutorial.

![SALES_APP showing Calendar](../images/testAppCalendar.png)

## Prerequisites

Before doing the tutorial, complete the tutorials [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.") and Tutorial: Developing a Desktop Application.

**Subtopics**

  1. [Create a Library and Menus](tutorialDesktop2_CreateLibraryAndMenus.md)  
In this step, we will create a menu bar with three drop-down menus (File, Edit, and Help). Menus, like other global objects, are stored in a library, which we need to define first.
  2. [Create a Help File and SALES_ABOUT Form](tutorialDesktop2_CreatingHelp.md)  
In this step, we create an HTML help page and a form to display version information about the application. These are called from the Help menu options we created in the previous step.
  3. [Add the Menu Bar to the Form and Application](tutorialDesktop2_Add_MenuBar.md)  
In this step, we will edit the form and application definitions to use the menus we have previously defined. 
  4. [Create a Form to Show a Calendar](tutorialDesktop2_CreatingCalendarPopup.md)  
In this step, we create a popup form that displays a calendar widget so that the user can select a date instead of typing one in. 
  5. [Deploy the Updated Application](tutorialDesktop2_DeployUpdatedApp.md)  
To deploy your enhancements to the Sales Order Application, you need to update the deployment archive. In fact it is an even better idea to create a new UAR file and configure Uniface to use it first.