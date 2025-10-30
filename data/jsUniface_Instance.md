[📋 Table of Contents](../toc.md)

---

# uniface.Instance

The uniface.Instance object provides access to selected properties and methods of the component instance that it represents.

## Functions

Table 1. Data Addressing Functions Function |  Description  
---|---  
[getComponentName](jsUniface_getComponentName.md "Returns the component name of this component instance, or the main component instance.") |  Returns the component name of this uniface.Instance.  
[getData()](jsUniface_getData.md "Serialize the component data from the specified component instance into a string with JSON content.") |  Serializes the component definition, layout, and data of the specified uniface.Instance into a JSON stream.  
[getEntities](jsUniface_getEntities.md "Returns an array of uniface.Entity objects contained by the current object, or by the main instance.") |  Returns an array of uniface.Entity objects representing the outer entities of the uniface.Instance.   
[getEntity](jsUniface_getEntity.md "Get the named entity in the specified occurrence or component instance, or the main instance.") |  Returns the uniface.Entity object that represents the named outer entity.  
[getName](jsUniface_getName.md "Returns the fully qualified name of the object.") |  Returns the name of the uniface.Instance  
[getParent](jsUniface_getParent.md "Returns an API object that represents the parent of the current object.") |  Returns null because a uniface.Instance is always a top-level object.  
[getShortName](jsUniface_getShortName.md "Returns the unqualified name of the current object.") |  Returns the short name of the current uniface.Instance. For a component Instance, this is the same as its name. However, other API objects have a similar function that returns shorter names than getName.  
[getType](jsUniface_getType.md "Returns a constant string denoting the object type.") |  Returns a constant string denoting the uniface.Instance type: uniface.TYPE_DSPINSTANCE.  
isEqualTo |  Checks whether the uniface.Instance object is the same as another uniface.getInstance object.  
setData() |  Deserializes and loads component instance information (component definition, layout, and data) from a JSON stream into the specified uniface.Instance object.  
  
Table 2. Invocation API Functions Function |  Description  
---|---  
[activate()](jsUniface_activateDSPinstance.md "Asynchronously activates an operation on the current component instance, or the main instance.") |  Activate an operation or supported trigger on the current component instance. The called operation can be executed on the client or the server, depending on how it is declared.  
remove |  Detach and delete the current component instance, detaching any child instances  
  
## Description

The uniface.Instance object represents an instance of a Uniface component, including its data and layout. Each instance may have multiple views which can be used to present the data. 

It is returned by the uniface.getInstance function. The getParent function of a uniface.Entity object can also return a uniface.Instance object.

If there is only one uniface.Instance or you want to address the main instance, you can use the following operations on the uniface object directly: activate, getComponentName, getEntity, and getEntities. Thus:

     uniface.activate(args);

is a synonym for

     uniface.getInstance().activate(args);

**Subtopics**

  * [getComponentName](jsUniface_getComponentName.md)  
Returns the component name of this component instance, or the main component instance.
  * [getData()](jsUniface_getData.md)  
Serialize the component data from the specified component instance into a string with JSON content. 
  * setData()  
Load component data from a JSON stream into the specified uniface.Instance object.
  * [activate()](jsUniface_activateDSPinstance.md)  
Asynchronously activates an operation on the current component instance, or the main instance. 
  * remove  
Removes a component instance from memory.

**Related Information**  

[getInstance](jsUniface_getInstance.md "Returns a reference to the uniface.Instance object that represents a given DSP instance name on the browser.")

[getInstance](jsUniface_getInstance2.md "Returns a reference to the uniface.Instance object that contains the current object.")

[getInstanceNames](jsUniface_getInstanceNames.md "Returns an array of names of the component instances that are currently available on the browser.")

[getParent](jsUniface_getParent.md "Returns an API object that represents the parent of the current object.")

[DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.")