[📋 Table of Contents](../toc.md)

---

#  Tutorial: Developing a Web Application with Static Server Pages

In this tutorial, you build a web application using static server pages. The application allows you to create, retrieve, and update sales orders and their order lines in a web environment. 

![SALESS_ORDER static server page \(USP\)](../images/chromeOrderUsp3.png)

This tutorial is for developers who are new to Uniface web development. It provides enough help for you to build and test a static web application in the Uniface Development Environment. For more information, see Developing Web Applications.

## Prerequisites

Before starting this tutorial, you must have created the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.").:

## Objectives

In this tutorial, you learn how to:

  * Create static server page components

  * Define the component structure of server pages

  * Copy the component structure to the layout

  * Use the Server Page Layout Editor create and enhance the layout

  * Write Proc code in the triggers of a server page

  * Test a server page in the Development Environment

**Subtopics**

  1. [Create a Static Server Page](tutorialWebUsp_createUsp.md)  
In this step, we create a simple static server page (USP) and add the ORDER entity and fields to its component structure. 
  2. [Add Entity Control Buttons](tutorialWebUsp_AddEntityControls.md)  
In this step, we add buttons to the static server page so that we can create, save, and retrieve data. We also enable field validation and provide feedback to the user on the success and errors.
  3. [Add Order Lines and Occurrence Controls](tutorialWebUsp_AddOccurrenceControls.md)  
In this step, we add the ORDERLINE entity to the SALESS_ORDER component, and control buttons that enable you to add and delete order lines and orders.
  4. [Add Proc to Automatically Calculate Totals](tutorialWebUsp_AddProcForCalcTotals.md)  
In this step, we add Proc code to calculate the order line and order totals.