[📋 Table of Contents](../toc.md)

---

# Public and Partner Operations

Operations can be modified using the public or partner modifier. These determine whether an operation can be invoked from other components or only used internally.

Public operations can be invoked from other components. 

Partner operations can be invoked only from within a component; they are only visible for partners inside the same component. In other words, partner operations are less visible than public operations. Partner operations are typically used for making functional decompositions, similar to entries. They do not appear in the signature repository. 

Partner operations look similar to entries, but have a number of differences: 

  * Partner operations and public operations can only be used in an operations trigger; that is, either in the component Operations trigger, the entity Collection Operations trigger, or the entity Occurrence Operations trigger. 

  * Partner operations have a name scope; in other words, unlike entries, you can define a partner operation with the same name in different operations triggers. 

  * Partner operations can be activated universally using a handle and the -> operator. Entries must be called using the call Proc statement. 

  * Neither partner operations nor public operations currently support functions. 

## Example: Public Operation with XML Stream

    public operation getAccounts
    params
       xmlStream [dtd:account.olb] x: inout
    endparams
    
    xmlLoad x, "dtd:account.olb"
    retrieve/e "accountSsv.olb"
    xmlSave x, "dtd:account.olb"
    
    end; operation getAccounts

**Related Triggers**  

[Operations](Operations.md "Location for defining component operations.")

[Collection Operations](Collection_Operations.md "Location for defining entity-level Proc operations.")

[Occurrence Operations](Occurrence_Operations.md "Location for defining entity occurrence operations.")

**Related Information**  

[Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")