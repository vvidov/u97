[📋 Table of Contents](../toc.md)

---

# Entity-Level Processing 

Entity-level processing affects the current entity and is usually occurrence-based. Much of this processing is initiated at a higher level in the component, or indirectly by a sequence of events. 

Many events on higher levels cascade the processing to the entity level, such as storing data or reading data from the database. This is normal, but you cannot (or should not) reverse this process and attempt to influence higher-level processing from the entity level. 

For example, a retrieve statement at the component level activates the entity-level Read triggers of the occurrences represented inside the outermost current entity. 

## Entity- versus Occurrence-Based Processing

Most entity-level processing is occurrence-level processing. If you are processing an entity at run time, you are actually processing one or more of the occurrences of that entity in the component. At runtime, an entity is just a collection of occurrences.

Processing that is logically connected to the entity as a whole, that is, to the _collection_ and not to specific occurrences, can be defined in the Collection Operations trigger, and the Detail and On Error triggers. In Form components, the Help and Menu triggers also operate on the entity as a whole. 

All other entity-level triggers are actually occurrence triggers. The Proc in these triggers should be aimed at each occurrence that is present in the component, or at the occurrence that currently has focus (depending on the trigger and circumstances). 

For example, the Occurrence Gets Focus trigger is only relevant for one occurrence at a time (the one that is gets the focus). The user can cause the Occurrence Gets Focus trigger to be activated by placing the cursor in a field, which is always in an occurrence. 

**Related Information**  

Triggers: Standard