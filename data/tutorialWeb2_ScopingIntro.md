[📋 Table of Contents](../toc.md)

---

#  Tutorial: Enhancing the Web Application: Master-Detail Web Pages

In this tutorial, we enhance the web application to create a master-detail construction. It demonstrates the use of the DspContainer widget to embed multiple DSP components, the scope Proc declaration to control the data that is sent to and from the server, and the concept of data blocking while waiting for client-server communication to complete. 

![SALESW_ORDERLIST component showing newly-created blank order.](../images/chromeORDERLISTcomplete.png)

Using a DspContainer widget you can nest a second DSP component into the first. This allows you to split your web application into functional pieces, each with their own layout and logic, making them easier to maintain and reuse. 

Every DSP component instance on the server is represented by a DSP instance on the browser. By default, every DSP instance manages its own data exchange with its server-side counterpart. Scope declarations are used to control what data is exchanged per trigger or operation request and whether data of an other DSP instance needs to be included. .

To learn more about Uniface web applications, see Developing Web Applications. 

## Prerequisites

Before starting this tutorial you should have completed the following tutorials: 

  * [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.")

  * [Tutorial: Developing a Web Application](tutorialWeb1_Intro.md "In this tutorial, you will build a web application using dynamic server pages. The application enables you to create, retrieve and update sales orders and their order lines in a web environment.").

![Tip icon](../images/tip_icon.jpg)Tip: In this tutorial, you will substantially modify the SALESW_ORDER dynamic server page created in the previous tutorial. It may be helpful to create a duplicate of it under another name so that you have the results of the last tutorial available to you for comparison.

**Subtopics**

  1. [Create a DSP to Display a List of Orders](tutorialWeb2_create_master_dsp.md)  
In this step, we create a dynamic server page to act as the master in the master-detail construction, which will display a non-editable list of orders. 
  2. [Add a DSP Container to Display the Details Part](tutorialWeb2_addDspContainerForDetails.md)  
In this step, we will add a DSPContainer field to serve as the detail in the master-detail construction. 
  3. Edit DSPs to Display Details  
To enable the user to display the details of a specific order, add a Details button to the SALESW_ORDERLIST component. The button calls an operation on the SALESW_ORDER to do so. The scope statement ensures that the required data is included in each server request and response.
  4. [Enhance the Master-Detail Functionality](tutorialWeb2_enhanceMasterDetailFunctionality.md)  
In this step, we move buttons from the Details DSP to the parent DSP.

**Related Information**  

[scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.")