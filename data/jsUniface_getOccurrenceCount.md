[📋 Table of Contents](../toc.md)

---

# getOccurrenceCount

Returns the number of occurrences that are present in the entity.

EntityObject.getOccurrenceCount()

## Arguments

None.

## Return Values

Returnnumber of occurrences in this entity.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Description

The EntityObject is a uniface.Entity object returned by the getEntity function of the uniface.Instance object.

     var vInstance = uniface.getInstance("MUSICLIST");
    if (vInstance != null) {
        var vEntity = vInstance.getEntity("ITEMS.MUSICSHOP");
        if (vEntity != null) {
            alert("There are " + vEntity.getOccurrenceCount() + " items.");
        }
    }

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")