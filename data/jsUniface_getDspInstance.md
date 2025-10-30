[📋 Table of Contents](../toc.md)

---

# getDSPInstance

Returns a reference to the uniface.Instance object that represents a given component instance name on the browser. _Deprecated._

![Important icon](../images/caution_icon.jpg)Important: The function getDSPInstance is deprecated. Use getInstance instead. For more information, see getInstance.

uniface.getDSPInstance({InstanceName})

## Arguments

InstanceNamename of a component instance; optional

## Return Value

If an instance name was specified, this function returns a reference to the named uniface.Instance object, or null if there is no component instance with the given name. 

If no argument was specified, the main object is returned.

## Description

You can use the function uniface.getInstances to get a list of available DSP instances.

     var vInstance = uniface.getInstance("MUSICLIST");
    doSomethingWithInstance(vInstance);

**Available On**  

[uniface](jsUniface.md "The uniface object enables you to obtain information about DSP instances.")

**Related Information**  

getInstanceNames