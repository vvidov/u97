[📋 Table of Contents](../toc.md)

---

# Behavior

Behavior characteristics of the current component. 

Attribute | Value  
---|---  
Physical Property Name| FTYP  
Property Type| choice  
Value | Representation | Description  
---|---|---  
N| Normal|  Retrieves and stores database data. Can contain an unlimited number of occurrences of the painted entities. Maintains a hitlist. Clears data from memory when the component stops executing unless Keep Data in Memory is selected.   
L| Limited|  Retrieves only data for key fields and painted fields. Cannot store database data. Maintains a hitlist.   
R| Record|  Contains only one occurrence of the outermost entity at a time. Retrieves and stores database data. Does not maintain a hitlist.   
H| Help|  Contains only fixed text and area frames. Cannot store database data.   
  
## Description

This property defines restrictions to the behavior of the component. The default is Normal.

## Normal Behavior

Normal non-modal components stack in virtual memory. This means that Uniface does not clear the component from memory after use unless the Drop Component from Memory property is selected. This speeds the component loading process when the component is used more than once.

Uniface drops the data from a Normal component when the component is exited, unless the Keep Data in Memory property is set.

## Limited Behavior

Although it is possible to add or insert an occurrence on Limited components (using ^ADD_OCC), this is not useful because the data cannot be saved. To disable this behavior, enter the Proc code return (-1) in the entity-level Add/Insert Occurrence trigger.

You cannot remove an occurrence with ^REM_OCC because the database occurrence cannot be locked from a Limited component.

To force Uniface to run a Normal component as if it were a Limited component, you can run it with the run/query statement. To do this with a service, you must activate the service with the newinstance statement and set the instance property to Query=True. This saves you from having to maintain multiple copies of the same component, or writing additional Proc code.

This mechanism is ideal in situations where you want to use the same component for both data entry and retrieve-only browsing. For example, you could define a Normal form for issuing airline tickets in a travel agent's office and use run/query to run the same component at a check-in counter at the airport (where you would not want your check-in personnel to change the details of tickets).

Report components can only use Limited behavior.

## Form Components with Record Behavior

If the user uses a retrieve profile to retrieve an occurrence from the database on a form that has this property set to Record, Uniface first clears all data in the form, then retrieves the single selected occurrence from the database. If more than one occurrence matches the retrieve profile, only the first matching occurrence is retrieved.

![Note icon](../images/note_icon.gif)Note: If you have two or more outer entities on a form that his this property set to Record, Uniface adjusts the first outer entity to encompass all the other outer entities on the component. Therefore, using clear/e to clear data from the first outermost entity on a record component clears data from all the entities in the component's data structure.

You cannot use the ^ADD_OCC, ^INS_OCC, or ^REM_OCC structure editor functions on a Record form. To remove an occurrence, use ^ERASE. If you do not want a user to do this, ensure that there is no form-level Erase trigger defined.

## Form Components with Help Behavior

![Caution icon](../images/caution_icon.jpg)Caution:

You are advised not to define Help forms. This option is provided for compatibility with earlier versions of Uniface (prior to Uniface 7), for which the global help and message definitions were not possible. To define online help for your application, use the help Proc statement instead.

Help behavior automatically makes the form display-only. The form must include static text, and can also include area frames. 

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")