[📋 Table of Contents](../toc.md)

---

# getOccurrences 

Returns an array of uniface.Ocurrence objects held by this uniface.Entity.

Return =EntityObject.getOccurrences()

## Arguments

None.

## Return value

Returnan array of uniface.Ocurrence objects.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Description

## Example: JavaScript Data Addressing API

     var vInstance = uniface.getInstance("MUSICLIST");
    if (vInstance != null) {
        var vEntity = vInstance.getEntity("ITEMS.MUSICSHOP");
        if (vEntity != null) {
            var vOccs = vEntity.getOccurrences();
            for (var i =  0; i < vOccs.length; i++) {
                doSomethingWithOccurrence(vOccs[i]);
            }
            var vOcc = vEntity.getOccurrence(4);
            if (vOcc) {
                alert (vOcc + " has status " + vOcc.getStatus());            
            }
        }
    }

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")