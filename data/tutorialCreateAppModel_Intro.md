[📋 Table of Contents](../toc.md)

---

#  Tutorial: Modeling Application Data

In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.

When you model application data, you typically create several modeled entities that represent the tables in a database and the relationships between them. These modeled entities can then be used in components, which then inherit the definitions and default business logic from the model. 

Figure 1. SALES Application Model  
![Diagram of SALES application model, with ORDERS and ORDERLINE entities](../images/appModelDiagram.png)

Once the application model is defined, you can create application components that access data defined in the model. For desktop applications, you can create the user interface using form components. For web applications, you can use static or dynamic server pages. For mobile applications you can use dynamic server pages.

**Subtopics**

  * Create the SALES Application Model and Entities  
In this step, we create an application model object called SALES and two modeled entitiesORDERS and ORDERLINES.
  * Define the Fields of the ORDERS Entity  
In this step, we will define the fields of the ORDERS entity. 
  * Define the Fields of the ORDERLINE Entity  
In this step, we complete the field definitions for the ORDERLINE entity. 
  * Define the Primary Keys of Entities  
In this step, we define the primary keys of modeled database entities, ORDER and ORDERLINE.
  * Define Relationships Between Modeled Entities  
In this step, we define a relationship between the ORDERS and ORDERLINE entities.
  * [Analyze the SALES Model](tutorialAnalyzeModel.md)  
To ensure that the model has been correctly defined, analyze the SALES model.