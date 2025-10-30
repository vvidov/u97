[📋 Table of Contents](../toc.md)

---

# Component-Level Processing 

Component-level processing affects the whole component, such as saving all the data in the component, retrieving data into the component, and printing the visible data. 

If no operation is specified when a component is activated, the code in the Execute trigger is processed. The Execute trigger is the component's default operation and is represented in the component signature. It determines what happens first when a component is run. 

In user interface components, it should contain the Proc that determines what happens before the user actually sees a component on the screen. For example, it can be used to retrieve data into the component before it is displayed to the user. 

All other processing at the component level is based on single events that affect everything in the component. These events can include instructions from the user (such as closing the component, or clicking on a modal component to give it focus), Proc instructions (such as setformfocus), or asynchronous messages received from other components. 

## Cascading Processing

Many events occurring in triggers at the component level have a cascading effect on the next level down (the entity level), which in turn can affect the next level down (the field level). 

For example, a form component enables a user to retrieve all the data into the form, in a single action. When the user issues a request to retrieve data (by clicking a button or menu option that contains the macro "^RETRIEVE" instruction), the component's Retrieve trigger, which contains a retrieve Proc statement. When the retrieve statement is issued, Uniface activates the Read triggers of each entity occurrence represented within the dimensions of the outermost entity.

Because most events that happen at component level have a direct effect on the entities represented in the component, you must be able to influence the processing for each component entity. Where relevant, for each entity, you must be able to influence the processing for each component field. 

**Related Information**  

Triggers: Standard