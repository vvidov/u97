[📋 Table of Contents](../toc.md)

---

# Component Variables

Component variables are temporary, named data storage areas for a component. They are available to all Proc code in the component.

Use a component variable:

  * To store the results of aggregate calculations (such as running totals) before assigning the results to a field.

  * To maintain status flags.

  * As a temporary counter, for use during the component session.

  * To transfer data into break, header, and trailer frames when printing.

You can only use a component variable in the component for which it is defined. Use operation parameters or global variables to transfer data between components.

**Related Information**  

Variables

variables