[📋 Table of Contents](../toc.md)

---

# uniface.Occurrence

The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object. 

## Functions

Table 1. Data Addressing Functions Function |  Description  
---|---  
[getLabel](jsUniface_getFieldLabel.md "Returns the a Label object that represents the label associated with a field in the Occurrence.") |  Returns a Label object representing the label of the field.  
[getName](jsUniface_getName.md "Returns the fully qualified name of the object.") |  Returns the fully-qualified name of the Entity in the form ENTITY.MODEL.  
[getShortName](jsUniface_getShortName.md "Returns the unqualified name of the current object.") |  Returns the unqualified name of the current Entity in the form ENTITY.   
[getType](jsUniface_getType.md "Returns a constant string denoting the object type.") |  Returns a constant string denoting the object type: uniface.TYPE_OCCURRENCE.  
[getParent](jsUniface_getParent.md "Returns an API object that represents the parent of the current object.") |  Returns an uniface.Entity object that represents the parent of the current Occurrence.  
[getInstance](jsUniface_getInstance2.md "Returns a reference to the uniface.Instance object that contains the current object.") |  Returns the uniface.Instance object that represents the DSP instance of which this Occurrence is a part.  
[getIndex](jsUniface_getIndex.md "Returns the current index that this occurrence has in the array of occurrences returned by getOccurrences\(\) on its parent entity.") |  Returns the sequence number that the Occurrence has in the ordered set of its parent Entity's occurrences.  
[getStatus](jsUniface_getStatus.md "Returns the status of this uniface.Occurrence object.") |  Returns the status of the Occurrence.   
[getField](jsUniface_getField.md "Get the named field in the specified occurrence.") |  Returns the uniface.Field object that represents the specified field in this Occurrence  
[getEntity](jsUniface_getEntity.md "Get the named entity in the specified occurrence or component instance, or the main instance.") |  Returns a uniface.Entity object that represents the specified child entity of this Occurrence  
[getFields](jsUniface_getFields.md "Returns an array of uniface.Field objects contained by the current object.") |  Returns an array of uniface.Entity objects that represent the fields in the uniface.Occurrence object.  
[getEntities](jsUniface_getEntities.md "Returns an array of uniface.Entity objects contained by the current object, or by the main instance.") |  Returns an array of uniface.Entity objects that represent the entities that are direct children of the Occurrence  
[isEqualTo](jsUniface_isEqualTo.md "Indicates whether the current API object equals another API object, meaning that they both represent the same Uniface object.") |  Checks whether the uniface.Occurrence object is the same as another uniface.Occurrence object.  
  
Table 2. Occurrence API Functions Function |  Description  
---|---  
[discard](jsUniface_discard.md "Removes the Occurrence on the client.") |  Deletes the Occurrence on the client only.  
[insertNewAfter](jsUniface_insertNewAfter.md "Inserts a new occurrence after this occurrence.") |  Inserts a new Occurrence after this one.   
[insertNewBefore](jsUniface_insertNewBefore.md "Inserts a new occurrence before this occurrence.") |  Inserts a new Occurrence before this one.   
remove |  Deletes the Occurrence on the client. (A databases occurrences is marked for deletion on the server).  
[getProperty](jsUniface_getProperty.md "Returns the value of a property of this Uniface data object.") |  Returns the value of a property of the current occurrence  
setProperty |  Sets the specified occurrence property to a given value.  
[clearProperty](jsUniface_clearProperty.md "Restores the initial value of the specified property.") |  Restores the initial value of the specified property.  
[getProperties](jsUniface_getProperties.md "Returns the properties of this Uniface data object.") |  Returns the properties of the current occurrence.  
setProperties |  Sets properties for an occurrence.  
[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.") |  Restores the initial properties of the occurrence.  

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

**Related Information**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")