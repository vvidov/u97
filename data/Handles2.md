[📋 Table of Contents](../toc.md)

---

# Handles

A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.

For component instances of forms, reports, and services, handles provide an alternative to the activate statement when calling component operations. For the other types of objects, handles are the _only_ way in which you can call their operations. 

![Note icon](../images/note_icon.gif)Note: Handles cannot be used for asynchronous communication. This means that they cannot be used for components that are started asynchronously, and they cannot be used for dynamic or static server pages. These must be activated using the component instance name.

You can obtain handles using Proc functions, and call operations on the referenced object using the -> operator. For example, the following instruction obtains a handle to the current occurrence of the ADDRESS entity and calls an occurrence operation called setColor:

     $occhandle(ADDRESS)->setColor("red")

The handle data type makes it possible to assign handles to parameters and variables (local, component, and global), as well as to non-database fields. 

## Component Instance Handles

The newinstance command provides an option for using a handle when creating the component instance, instead of an instance name. 

In this case, the component instance uses a reference count mechanism to control its life spanwhen there are no more handles referencing the component instance (the reference count is set to 0), it is automatically deleted. In contrast, a component instance that has been created using an instance name (either by newinstance or activate) must be explicitly deleted.

     ; A trigger
    ; $myHandle$ is a component variable of type handle
    newinstance "TEST32121",$myHandle$
    $myHandle$->doSomething()
    ; end

For more information, see Reference Counting.

## Entity and Occurrence Handles

Uniface enables you to define operations on the occurrence and entity level, as well as the normal component-level operations. For example, you can define operations for retrieving and storing data, or looping through a collection of occurrences, in the Collection Operations trigger of an entity; or you can define operations that set occurrence properties in the Occurrence Operations trigger of the entity.

The only way to call these operations is to use handles to the entity collection (obtained by using $collhandle) and to the entity occurrence (obtained by using $occhandle). This makes it possible for one component to access an entity and occurrences of another component.

You can use an entity with a non-database field of data type handle to act as a reference collection, by filling multiple occurrences with handles and by exposing a set of collection operations. 

## Field Handles

Although fields do not have operations, the HTML widget does. The only way to call these widget operations is to obtain a field handle (using $fieldhandle) and invoke the widget operations using $widgetoperation. 

For example, the following Proc statement calls the loadURL widget operation on the F_HTML field:

     $fieldhandle(F_HTML)->$widgetoperation("loadURL",")

## OCX Handles

To interact with an ActiveX control, you need to use a dedicated OCX handle to activate the extended triggers of the control it contains. For example, the following code calls extended triggers for a media player control to set some of its properties:

     ;$vOCXHandle$ is a component variable of type handle
    $vOCXHandle$ = $ocxhandle("OCX_FLD")
    $vOCXHandle$->set_AutoStart("true")
    $vOCXHandle$->SetWantMouseEvents("true")
    $vOCXHandle$->setWantErrors("true")
    $vOCXHandle$->get_AutoStart(CHK_AUTOPLAY)

**Subtopics**

  * Reference Counting  
An object that is managed using a handle keeps track of all the places where a reference to it is stored. When the number of references to the object drops to 0, it is deleted. The object stays alive as long as there are still references to it. The number of references to an object is known as its reference count.
  * Obtaining Handles  
To obtain a handle, use the Proc function that is appropriate to the object. You can then activate exposed operations on the referenced object.
  * [Activating Operations Using Handles](ActivatingOperationsUsingHandles.md)  
After obtaining the handle of an object, you can activate the object's exposed operations using the handle operator (->). The return value of an operation that has been activated using a handle is returned inline.
  * Passing Handles as Variables and Parameters  
The handle data type makes it possible to assign handles to parameters and variables (local, component, and global), as well as to non-database fields.

**Proc**  

newinstance

[$occhandle](occhandle.md "Return the handle of the current occurrence of the requested entity.")

[$instancehandle](instancehandle.md "Return the handle of the requested instance.")

[$collhandle](collhandle.md "Return the handle of the specified entity.")

[$ocxhandle](ocxhandle.md "Return the handle of the requested OCX object.")

[$fieldhandle](fieldhandle.md "Return a partner handle to the widget that is currently bound to the specified field of the current occurrence.")

**Related Information**  

[Component Instances](component_instance.md "A component instance is a runtime version of a Uniface or non-Uniface component. It is possible to have multiple instances of the same component running simultaneously.")

Operations

[Collection Operations](Collection_Operations.md "Location for defining entity-level Proc operations.")

Occurrence Operations