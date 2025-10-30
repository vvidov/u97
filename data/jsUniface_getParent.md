[📋 Table of Contents](../toc.md)

---

# getParent

Returns an API object that represents the parent of the current object.

Object.getParent()

## Arguments

None

## Return Value

Returns one of:

  * nullif Object is a uniface.Instance (a top-level object)

  * uniface.Instance object

  * uniface.Entity object

  * uniface.Occurrence object

  * uniface.Field object

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Example: Get the Parent Occurrence of a Field

The parent a field object is an occurrence. The this keyword always refers to the current object (in this case, the field), so to get its parent occurrence, use this.getParent(). For example:

     ; Detail trigger of field
    webtrigger
     javascript
       this.getParent().remove(); ; remove the occurrence (marking it for deletion if it exists on the server)
     endjavascript
    end 

**Available On**  

uniface.Instance

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")