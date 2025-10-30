[📋 Table of Contents](../toc.md)

---

# Effects of Proc Statements on Instance-Level Proc Functions

The effect of Proc statements such as clear/e is determined by the relationships between component entities.

When several related entities are painted on a component instance, the operation of Proc statements such as clear/e are intuitive. For example, if only related entities are painted on a components, performing a clear/e on the outermost entity sets the f$instancemod and $instancedb to 0 because _all_ entity-level flags have been cleared:

However, if unrelated entities are painted on a component, performing a clear/e on an outermost entity does not necessarily have the same effect. The modification and database origin flags are set only for the specified entity and its related entities, but not for unrelated entities. Therefore, these same Proc functions are _not_ set to 0. Their value depends on the status of the other, unrelated, entities. 

**Related Information**  

[clear](clear.md "Clear data from the component or entity.")

[$instancedb](instancedb.md "Return an indication whether data in the current instance has been retrieved from a database.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")