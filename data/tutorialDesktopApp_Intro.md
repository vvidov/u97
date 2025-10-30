[📋 Table of Contents](../toc.md)

---

#  Tutorial: Developing a Desktop Application

In this tutorial, you will create a simple client/server Uniface application for sales orders. The application enables you to create, retrieve, and update orders, including their order lines. 

![SALES_ORDER form running in startup shell](../images/appStarted.png)

This tutorial is intended for developers who are new to Uniface. It provides enough information to get you started in using the Uniface Development Environment to develop applications. However, it does not cover all the basic aspects of Uniface. For more information, see About Uniface.. 

## Prerequisites

Before starting this tutorial, you must have created the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.").

## Objectives

In this tutorial, you will learn how to:

  * Create a form component, and define its data structure and layout

  * Use Proc code to influence behavior

  * Compile and test components

  * Use Uniface function keys to perform data I/O, such as store and retrieve, at runtime

  * Create a startup shell in which to run a desktop application

  * Deploy a desktop application

**Subtopics**

  1. [Create a Form for the User Interface](tutorialCreateForm.md)  
In this step, we create a Form component called SALES_ORDER which will provide the user interface for maintaining sales orders. 
  2. [Compile and Test the Component](tutorialCompileTestForm.md)  
In this step, we compile and test the form, creating some orders and their order lines, storing and retrieving the data.
  3. Refine the User Interface  
In this step we improve the layout, and add control buttons to add, save, and retrieve orders
  4. [Create a Startup Shell](tutorialCreateAppShell.md)  
In this step we create a startup shell (SALES_APP) that activates SALES_ORDER form.
  5. [Deploy the Application](tutorialDeployDesktopApp.md)  
In this tutorial, we create a Uniface deployment archive and a desktop shortcut to start the application.