[📋 Table of Contents](../toc.md)

---

#  Tutorial: Developing a Web Application

In this tutorial, you will build a web application using dynamic server pages. The application enables you to create, retrieve and update sales orders and their order lines in a web environment. 

![Sales Order DSP](../images/chromeDspSALESW_ORDER3.png)

This tutorial is for developers who are new to Uniface web development. It provides enough help for you to build and test a web application in the Uniface Development Environment. However, it does not cover all the basic aspects of Uniface.For more information, see About Uniface and Developing Web Applications.

## Prerequisites

Before starting this tutorial, you must have created the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.").:

**Subtopics**

  1. [Create a Dynamic Server Page for the User Interface](tutorialWeb1_CreateDSP.md)  
In this step, we create a dynamic server page component, which will provide the user interface for the web application. 
  2. [Add Entity Control Buttons](tutorialWeb1_ControllingEntities.md)  
In this step, we add buttons to the dynamic server page so that we can create, save, and retrieve data.
  3. [Add Order Lines and an Occurrence Control Button](tutorialWeb1_AddOrderlines.md)  
In this step, we add the ORDERLINE entity to the component, and a button to add order lines to an Order occurrence. We'll also add a bound error element to report syntax errors.
  4. [Add Total Calculation and Delete Controls](tutorialWeb1_CalcAndDelete.md)  
In this step, we complete the DSP by adding some Proc to calculate totals, and some buttons so you can delete ORDERLINE and ORDER entities.