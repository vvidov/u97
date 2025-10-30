[📋 Table of Contents](../toc.md)

---

# Define the Primary Keys of Entities

In this step, we define the primary keys of modeled database entities, ORDER and ORDERLINE.

## Before You Begin

It is assumed that you have already defined modeled entities ORDERS.SALES, and ORDERLINE.SALES. For more information, see Define the Fields of the ORDERS Entity and Define the Fields of the ORDERLINE Entity.

Key definitions define a primary, indexed, and/or candidate keys for database entities. Non-database entities do not require keys. 

  1. Define the primary key of the ORDERS.SALES entity as ORDERNUM.

     1. In the Define Entity form, select ORDERS and click Keys (or choose Go To ► Keys from the menu). 

The Define Key form is displayed

     2. Optionally enter a description for key 1, which is always the primary key.

     3. Select ORDERNUM as the Key Field and click Add to make the ORDERNUM field part of the primary key definition..

Key properties are shown in the Details of 1 section.

Typespecifies the key type (Primary, Candidate, or Index). The first key definition is always of type Primary, and is mandatory for all database entities. The combined data of the primary key fields are unique for every occurrence (row) in the database.

     4. Press OK to close the key editor and return to the entity editor. 

  2. Define the primary key of the ORDERLINE.SALES entity as a compound key.

To uniquely identify an order line in an order, we need both the identifiers of both the ORDER and the ORDERLINE.

     1. Select ORDERLINE and click Keys.

     2. In the Define Key form, select ORDERLINE_NUM and click Add.

     3. Now select ORDERNUM and click Add.

Figure 1. Primary Key of ORDERLINE.SALES  
![Primary key definition of ORDERLINE.SALES entity](../images/defineKeyORDERLINE.png)

  3. Click OK to return to the Define Entity form.

**Related Information**  

[Keys](keys.md "Keys provide a mechanism for uniquely identifying occurrences of entities, for maintaining relationships between entities, and for improving data retrieval. Once defined in the model, Uniface can automatically handle all processing related to referential integrity, locking, and foreign key transport.")