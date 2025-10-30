[📋 Table of Contents](../toc.md)

---

# Component Layout and Structure

For presentation components, the layout determines the data structure. Thus, related entities are nested within each other, and component fields can only be defined inside entities. For form components, it is possible to change the layout at runtime using Proc, for example repositioning fields to ignore entity boundaries. However, the layout in the development object always reflects the data structure. 

If modeled entities are defined in a relationship in the application model, you need to draw them one inside the other on the component. This defines the physical path from the parent entity to each child entity. As a result, you may have to draw an entity even if it is not visible to the user. For example, if you want to display an employee with all the projects they are assigned to, you need to draw the Employment entity that is used to associate the Employee and Project entities.

Figure 1. Layout Reflecting Data Structure  
![Component data structure is expressed in layout](../images/DataLayout.png)

Entities that have no relationship with each other should not be nested, but positioned separately. 

## Layout Independent of Structure

In forms, the _runtime_ layout can be made independent of the data structure using $paintedfieldproperties. For example, fields can be displayed outside the entity borders, or have overlapping entities and fields. This makes more efficient use of screen real estate and provides more flexibility in user interface design. 

Although the data structure is not reflected in the runtime layout, it still governs Uniface processing and navigation. For example, when tabbing from one field to another, the sequence can be nonsequential and confusing to the user. If the order of fields does not match the order of fields in the data structure, you will need to program the correct navigation sequence in Proc.

**Subtopics**

  * Layout of Repeated Occurrences  
Components often present repeated occurrences of entities. Each component entity in a form or report component has an occurrence handle that is displayed when the entity is selected. 
  * Component Size and Position  
The Top and Left properties of a form determine the position of the component in relation to the application window, both in the Development Environment and at runtime. The Depth and Width properties only affect the size of the component canvas in the layout editor. These properties are not the same as the absolute position and size that you can set using $windowproperties at runtime. 

**Related Information**  

Component Data Structure