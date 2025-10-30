[📋 Table of Contents](../toc.md)

---

# Create the SALES Application Model and Entities

In this step, we create an application model object called SALES and two modeled entitiesORDERS and ORDERLINES.

The application model contains modeled entities that define the application data as well as default behavior and appearance. Most entities define database tables needed to store application data. They are mandatory for an application with database I/O. Entities in the model can be reused in components.

  1. Start the Uniface IDE.

The Start Page enables quick access to the most-commonly used editors required for each type of application. 

  2. Create an application model called SALES.

In Uniface, a model is the container object for one or more entity, key, and relation definitions.

     1. From the Start Page, click the Model shortcut to start the Model Editor. 

![Shortcut to Model Editor in Desktop theme on Start Page of Uniface Development Environment](../images/modelEditorLink.png)

![Tip icon](../images/tip_icon.jpg)Tip: All application development starts with modeling, so whether you select Mobile, Web, or Desktop, a shortcut to the Model Editor is always available. 

     2. To define a new model, select New and enter the name SALES, and add a Description. 

![Application Model Properties of SALES model](../images/createSalesModel.png)

  3. Create an entity called ORDERS in the SALES model.

     1. In the Define Application Properties form, select SALES, and press the Entities button (or choose Go To ► Entities).

     2. Define a new entity: Click New and enter the name ORDERS and an optional Description. 

![Tip icon](../images/tip_icon.jpg)Tip: Usually entity names are singular, but order is a reserved word in many databases, so the plural ORDERS is used instead. For more information, see [Names of Uniface Objects](Names_of_objects.md "When naming Uniface objects, use the allowed syntax for the object name and avoid using words that are reserved for use within Uniface and your own environment, including your operating systems and DBMSs.").

  4. Click New again to create an entity called ORDERLINE.

Figure 1. ORDERS and ORDERLINE Entities in the SALE Model  
![Model Editor showing ORDERS and ORDERLINE entities of SALES model.](../images/createOrderlineEntity.png)

  5. Examine the entity properties.

Entities can represent database tables, where the entity name is the table name, or a collection of user interface controls, or a collection of temporary information. The ORDERS and ORDERLINE entities represent tables in a database, and each entity has the following properties to control database access:

     * Lockingspecifies the default locking strategy used while performing data I/O. 

     * Data Accessdetermines whether the entity is used for database I/O. 

     * DBMS Pathspecifies the default path of the entity to the database. If set to Not in database, the entity cannot perform any database I/O. 

We will use the default values for both properties.

  6. Optionally, choose File ► Create Shortcut to add a shortcut to the SALES application model on the Start Page.

![Shortcut to SALES Model on Start Page](../images/scModel.png)

**Related Information**  

[Application Models](models.md "The Uniface application model is a set of definitions that describe the data structure, default properties for defining and displaying data, and default application behavior. Objects in the model can inherit definitions from each other, and model definitions are subsequently inherited by components based on the model.")

[Entities](entities.md "An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use.")

Working with Shortcuts