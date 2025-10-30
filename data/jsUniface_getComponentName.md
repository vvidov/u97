[📋 Table of Contents](../toc.md)

---

# getComponentName

Returns the component name of this component instance, or the main component instance.

Instance.getComponentName()

## Arguments

None

## Return Value

Returns the component name of the component instance.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

     var vInstance = uniface.getInstance("MUSICLIST");
    if (vInstance != null) {
        showComponentName(vInstance.getComponentName());
    }

**Available On**  

[uniface](jsUniface.md "The uniface object enables you to obtain information about DSP instances.")

uniface.Instance