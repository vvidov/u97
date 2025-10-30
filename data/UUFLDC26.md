[📋 Table of Contents](../toc.md)

---

# Global Updates - Fields

Retrieve and update the definitions of one or more fields.

In this form, you can retrieve one or more component fields using a basic retrieve profile, and update the properties of a single field. 

To access more extensive functionality or execute an update, use the following buttons:

Table 1. Global Updates ButtonsButton | Description  
---|---  
Profile | Define a more detailed retrieve profile than is possible in the Global Updates form. Opens the Define Profile form, in which you can define a retrieve profile that uses any of the available object properties itself.  
Set Props | Define the properties to be changed for the retrieved objects.  
Set Triggers | Define the triggers to be changed for the retrieved objects.  
Update | Update the retrieved objects with the changes made to properties and triggers.  
OK | Save the objects with any updates and close the Global Updates form.  
Cancel | Close the Global Updates form, without saving any changes made.  
  
![Caution icon](../images/caution_icon.jpg)Caution:

Exercise great care in modifying multiple objects. If the retrieve profile used to identify objects for global update results in objects being retrieved that should not be changed, or if an important property is modified, the application may no longer work. Once changes have been applied and saved, they cannot be revoked. Also, data constraints that normally apply to parameters are not checked when performing global updates. 

## Fields

Use the following fields to specify a profile to retrieve the fields you want to update:

  * [Model Name](MODEL_GLOBAL_UPDATES.md "Enter the name or a retrieve profile for the application model containing the objects to be updated.")

  * [Entity Name](NAME_GLOBAL_UPDATES_ENTITIES.md "Enter the name or a retrieve profile for the entities to be modified.")

  * [Supertype](SUBTYPE_OF_GLOBAL_UPDATES.md "Name of the entity of which the current entity is a subtype.")

  * [Description](GLOBAL_UPDATES_DESC.md "A description that you can use for information and retrieval purposes.")

  * Details displays properties of the selected component field.

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")

**Related Information**  

[Global Updates Facility](Global_Updates_faciltity.md "The Global Updates facility enables you to simultaneously update many objects in an application.")

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")