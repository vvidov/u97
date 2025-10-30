[📋 Table of Contents](../toc.md)

---

# Related Component Entities

Entities are related if they are defined in a relationship in the application model. When used in components, related entities must be nested inside each other so that Uniface can enforce the relational integrity. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.

Entities that are nested in other component entities are known as _inner entities_. A component entity that has only the component as parent is known as an _outer entity_. 

The multiplicity of the relationship between nested, related entities affects the default data update behavior: 

  * If the inner entity represents the many side in a one-to-many relationship with the parent entity, it is called a _down entity_. By default, Uniface supports full create, read, update, and delete operations on both entities. 

  * If the inner entity represents the one side in a one-to-many relationship with the parent entity, it is called an _up entity_. Deleting the parent entity is subject to delete constraints. 

For example, a department can have many employees and each employee can be assigned to several projects. The following illustration shows the model that represent this (with an Employment entity to handle the many-to-many association between Employee and Project):

Figure 1. Data Model  
![Graphical content.](../images/datamodel.jpg)

If you want to retrieve the Department and all its Employees, you can put the Employee entity as a child of the Department entity. In this case, the child entity is a down entity, because it represents the many side in a one-to-many relationship.

Figure 2. Data Structure with Down Entity  
![Graphical content.](../images/childcomponentdown.jpg)

If you want to display an Employee and all the Projects the employee has been assigned to, you can put the Project entity as a child of the Employee entity. Because the Employment entity sits between them, it also needs to be included in the data structure. In this case, the Project is an up entity, because Project represents the many side in a one-to-many relationship with Employment. You can add, update and delete Employees and Employments, but not projects.

Figure 3. Data Structure with Up and Down Entities  
![Graphical content.](../images/childcomponentdownup.jpg)

When creating a data structure, you need to ensure that you correctly nest related entities to reflect the path in the model. Otherwise, you have to explicitly write code instead of letting Uniface handle the following: 

  * Retrieving related occurrences from the database 

  * Transporting foreign keys 

  * Enforcing referential integrity constraints 

**Related Information**  

Define Related Entities in the Component Structure