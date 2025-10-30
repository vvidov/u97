[📋 Table of Contents](../toc.md)

---

# uniface.DSPInstance

The uniface.DSPInstance object provides access to selected properties of the DSP component instance that it represents. _Deprecated._

![Important icon](../images/caution_icon.jpg)Important: The object uniface.DSPInstance is deprecated. Use unifaceInstance instead. For more information, see uniface.Instance.

## Functions

Table 1. Data Addressing Functions Function |  Description  
---|---  
getName |  Returns the name of the uniface.Instance  
getShortName |  Returns the short name of the current uniface.Instance. For a DSPInstance, this is the same as its name. However, other API objects have a similar function that returns shorter names than getName.  
getType |  Returns a constant string denoting the uniface.Instance type: uniface.TYPE_DSPINSTANCE.  
getParent |  Returns null because a uniface.Instance is always a top-level object.  
getComponentName |  Returns the component name of this uniface.Instance.  
getEntities |  Returns an array of uniface.Entity objects representing the outer entities of the uniface.Instance.   
getEntity |  Returns the uniface.Entity object that represents the named outer entity.  
isEqualTo |  Checks whether the uniface.Instance object is the same as another uniface.getInstance object.  
  
Table 2. Invocation API Functions Function |  Description  
---|---  
[activate()](jsUniface_activateDSPinstance.md "Asynchronously activates an operation on the current component instance, or the main instance.") |  Activate an operation or supported trigger on the current DSP instance. The called operation can be excuted on the client or the server, depending on how it is declared.  
remove |  Detach and delete the current DSP instance, detaching any child instances  
  
## Description

The uniface.Instance object is returned by the uniface.getInstance function. The getParent function of a uniface.Entity object can also return a uniface.Instance object.

**Related Information**  

getInstance

getInstance

getParent

[DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.")