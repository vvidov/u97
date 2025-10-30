[📋 Table of Contents](../toc.md)

---

# getInstance

Returns a reference to the uniface.Instance object that represents a given DSP instance name on the browser.

uniface.getInstance({InstanceName})

Example: var vInstance = uniface.getInstance("MUSICLIST");

## Arguments

InstanceNamename of a component instance; optional.

## Return Value

If InstanceName specified, this function returns a reference to the named uniface.Instance object, or null if there is no component instance with the given name. 

If InstanceName is not specified, a reference to the main (outermost) instance of the DSP is returned. 

## Description

You can use the function uniface.getInstanceNames to get a list of available component instances, and then use getInstance to obtain a specific uniface.Instance object.

     var vInstanceNames = uniface.getInstanceNames();
    for (var i = 0; i < instNameArray.length; i++) {
        var vInstance = uniface.getInstance(instNameArray[i]);
        doSomethingWithInstance(vInstance);
    }

**Available On**  

[uniface](jsUniface.md "The uniface object enables you to obtain information about DSP instances.")

**Related Information**  

[getInstanceNames](jsUniface_getInstanceNames.md "Returns an array of names of the component instances that are currently available on the browser.")

uniface.Instance