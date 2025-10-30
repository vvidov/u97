[📋 Table of Contents](../toc.md)

---

#  Tutorial: Enhancing the Web Application: Executing Logic in Browser

In this tutorial, we enhance the web application with JavaScript that is executed in the browser. This provides more interactivity and reduces the round-trip communication required between the browser and the server.

For more information about the concepts demonstrated in this tutorial, see [Executing Logic in the Browser](ExecutingLogicInBrowser.md "Uniface provides extensive support for executing logic in the browser, making it possible to reduce unnecessary data exchange between the client and the server.").

To learn more about Uniface web applications, see Developing Web Applications. 

## Prerequisites

Before starting this tutorial, you should have completed the following tutorials: 

  * [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.")

  * [Tutorial: Developing a Web Application](tutorialWeb1_Intro.md "In this tutorial, you will build a web application using dynamic server pages. The application enables you to create, retrieve and update sales orders and their order lines in a web environment.")

  * [Tutorial: Enhancing the Web Application: Master-Detail Web Pages](tutorialWeb2_ScopingIntro.md "In this tutorial, we enhance the web application to create a master-detail construction. It demonstrates the use of the DspContainer widget to embed multiple DSP components, the scope Proc declaration to control the data that is sent to and from the server, and the concept of data blocking while waiting for client-server communication to complete.")

It can also be helpful to have some familiarity with JavaScript. This scripting language is easy to learn and use, and there are useful tutorials on the Internet. 

![Tip icon](../images/tip_icon.jpg)Tip: In this tutorial, you will substantially modify the SALESW_ORDER component created in the previous tutorials. It may be useful to create a duplicate of this component under another name so that you have the results of the last tutorial available for comparison.

**Subtopics**

  1. [Define OnChange Triggers for UNIT_PRICE and QUANTITY](tutorialWeb3_DefineOnChangeWebTrigggers.md)  
In this step, we will define OnChange web triggers for the UNIT_PRICE and QUANTITY fields of the ORDERLINE entity. In this way, the calculations for the line and order totals can occur in the browser instead of the server.
  2. [Add a User-Defined JavaScript Function](tutorialWeb3_AddUserDefineJavaScript.md)  
In this step, we add a JavaScript function to correct rounding errors that can occur in computer calculations.
  3. [Define and Activate a Web Operation](tutorialWeb3_DefineActivateWebOperation.md)  
In this step, we will create a web operation to calculate the order total, and then activate this calculation from the OnChange web triggers.

**Related Information**  

[APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.")