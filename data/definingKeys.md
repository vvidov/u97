[📋 Table of Contents](../toc.md)

---

# Defining Keys for Modeled Entities

You need to define the primary keys of entities before you can define the relationships. You can optionally define candidate keys.

You must define a primary key before you can define other keys for the entity.

  1. To define a primary key: 

     1. In the Model Editor, from the Define Entities dialog box, click Keys. 

The Define Keys dialog box is displayed. 

     2. Enter a Description (such as `PK`) for the first key. 

The first key must always be the primary key for the entity.

     3. Add the field or fields that should comprise the primary key.

  2. To define a candidate or index key:

     1. In the Define Keys dialog box, click New and enter a Description.

     2. Select the key Type.

     3. Use Add and Remove to specify the fields that comprise the key. 

     4. For Candidate key types, use the Validate checkbox to determine whether the field is validated automatically.

If you disable this check box, the selected field can only be validated by explicitly using the validatekey Proc statement. For example, validatekey "MyEnt","CandidateKey". 

## What to Do Next

After the keys are defined, you can create the relationships between entities. For more information, see [Defining Relationships](Define_a_relationship.md "Before defining a relationship, ensure that you have defined the fields and keys that will be used in the relationship.").