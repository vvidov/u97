[📋 Table of Contents](../toc.md)

---

# Modeling the Application

The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.

To define an application model:

  1. From the Start Page, select Desktop, Web, or Mobile, and click the link to start the Model Editor. 

Alternatively, choose Editors ► Model.

  2. Click New, and enter the model Name, Description, and optional Comments.

  3. Define the entities within the model. Click Entities. For more information, see Defining Modeled Entities.

  4. For each entity, define its fields. Click Fields. For more information, see Defining Modeled Fields.

If the entity is the _many_ side of a one-to-many relationship, ensure that you create a field to serve as a foreign key.

  5. For each entity, specify its primary key and optionally candidate and index keys. Click Keys. For more information, see Defining Keys for Modeled Entities.

  6. If required, define subtype entities for specific contexts. For more information, see Defining Subtype Entities.

  7. Define any relationships between entities. Select the one entity in a one-to-many relationship and click Relationships. For more information, see Defining Relationships.

Both entities must be defined and contain a primary or candidate key. 

  8. Optionally, enhance the model with Proc code. Click Triggers. For more information, see Proc.

In the application model, triggers are available only for entities and fields. Default Proc code is provided for some triggers, but you can edit the code in these and any other triggers.

Proc code written in the model definition can be overridden by code written in the component. 

  9. Analyze the model to ensure it is valid. Do one of the following:

     1. Choose File ► Analyze Model.

     2. Start Uniface with the /con command line switch, giving the name of the application model as a parameter. 

For example: /con mymodel.

Uniface checks that the entities and relationships are defined correctly and records the information in entity descriptors in ULANA. 

## What to Do Next

Once the application model is complete, you can construct components that use these definitions to define the data they require.

**Related Information**  

Creating, Editing, and Exporting Model Diagrams