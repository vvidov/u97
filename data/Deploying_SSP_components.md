[📋 Table of Contents](../toc.md)

---

# Deploy Stored Procedure Components

  1. Edit the $SSP path in the appropriate assignment file to point to the location of your stored procedure components. You must explicitly map the $SSP path, because it has no default mapping.

  2. If a component has multiple implementations (including a stored procedure component which is not set to default), use the [[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.") section to explicitly assign the component to a DBMS connection.

  3. Review transaction control within your application. By default, DBMS transaction control is not affected by the execution of a stored procedure. However, if transaction control is manipulated within a stored procedure, Uniface cannot guarantee a correct transaction state.

![Note icon](../images/note_icon.gif)Note: Multiple (parallel) transactions are supported. A stored procedure runs in the same transaction as the calling Uniface component.

**Related Information**  

Naming Specifications for Service Store Procedures