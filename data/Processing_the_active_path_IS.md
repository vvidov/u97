[📋 Table of Contents](../toc.md)

---

# Trigger Activation and the Active Path

At any point when the structure editor is running, there is an active path which describes where the active data is. The active path determines the context of a structure editor function, which in turn determines the type of data validation trigger activated. 

The following steps show the typical processing done while a component is active: 

  1. Initial trigger processing, resulting in a field becoming active after the edit statement in the form's Execute trigger. 

  2. Current field processing, while the user remains in the current field. 

  3. Processing that occurs when the user moves from one field to another. This includes post-field data validation triggers for the current field, followed by pre-field data validation triggers for the new field. 

  4. Final data validation, which occurs when the user leaves the form. At this point, all the necessary post-field data validation triggers are activated. 

Figure 1. Typical Trigger Activation in a Form. 

The arrows in the illustration are numbered to show to which trigger activation they belong. 

![Typical trigger activation in a form](../images/pl16d2.jpg)

## Active Path

At any point when the structure editor is running, there is an active path which describes where the active data is. The active path determines the context of a structure editor function, which in turn determines the type of data validation trigger activated. For example, if the user moves to the next field, the triggers activated depend on whether the next field is in the same or a separate entity or occurrence and what actions have been performed on the current occurrence. 

Consider the illustrated form containing four entities. The form's Execute trigger contains the Proc statement edit FIELD1.A, which starts the structure editor for this form. The active path is initially null, meaning that no entity or field is active. By giving a field name as an argument to the edit statement, the active path is set to A/FIELD1. This functionality is implicit in the edit statement. 

Figure 2. Form Z Data Structure  
![Form Z Data Structure](../images/pl16d3.jpg)

## Rules for Processing the Active Path

The active path consists of nodes. Each node is a specific occurrence of an entity (an _entity node_), or a single field name that terminates the active path. The active path nodes that have changed determine which triggers are activated. When the active path changes:

  1. When going from a null path to a path with nodes, the relevant triggers should be activated. A null path does not contain a field or entity nodes, so the data validation triggers are not activated. 

  2. Declarative definitions are checked first (syntax and data type restrictions), then the data validation triggers are activated. 

  3. Data validation triggers and the corresponding event completion triggers are activated (if necessary) in the following order: 

     * Validate Fieldif the last node is a field that has been modified. 

     * Leave Fieldif the last node is a field. 

     * Validate Keyfor each entity node in the old active path that does not appear in the new active path, but only when a primary or candidate key field has been modified. 

     * Leave Modified Keyfor each entity node in the old active path that does not appear in the new active path, but only when a primary or candidate key field has been modified. 

     * Validate Occurrencefor each entity node in the old active path that does not appear in the new active path, but only for modified occurrences. 

     * Leave Modified Occurrencefor each entity node in the old active path that does not appear in the new active path, but only for modified occurrences. 

  4. After the data validation and event completion triggers have completed successfully, the Occurrence Gets Focus trigger for each new entity node in the active path is activated. 

  5. The order of activation for the Occurrence Gets Focus trigger is top-down. That is, the Occurrence Gets Focus trigger for the highest changed entity node is activated first, the lowest changed entity node is activated last. 

  6. If any data validation trigger activated due to a change in the active path returns a negative number, all pending processing is discarded. The active path is truncated to the point at which the trigger returned the negative value. 

To see how these rules can be applied, see [Active Path Processing Example](ExampleOfActivePathProcessing.md "In this example, it is possible to predict what happens when a user moves from FIELD1.A to FIELD2.B in a form.").

**Subtopics**

  * [Active Path Processing Example](ExampleOfActivePathProcessing.md)  
In this example, it is possible to predict what happens when a user moves from FIELD1.A to FIELD2.B in a form.