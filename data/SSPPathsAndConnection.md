[📋 Table of Contents](../toc.md)

---

# SSP Paths and Connection

Components are assigned to stored procedures using assignment files. All stored procedure components which have the default Stored Procedure Component implementation type are mapped to the $SSP path.

$SSP can point to a separate or shared DBMS connection. You must explicitly map the $SSP path, because it has no default mapping. Stored procedure components can also be mapped to an explicit DBMS connection, via the [[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.") section. Stored procedure components can also be located on a remote DBMS, and accessed via a Uniface Server. 

If a component has multiple implementations (including a stored procedure component which is not set to default), explicitly assigning the component to a DBMS connection in the [SERVICES_EXEC] section results in Uniface using the Stored Procedure Component implementation. 

Uniface ensures that a DBMS connection is established before a stored procedure component operation executes the activate Proc statement. 

## Example: Mapping Stored Procedure Components to a Connection

All stored procedure components are mapped to the $ORA2 (via $SSP) connection, with the exeption of component_1, which is mapped to the $ORA1 connection. 

    [PATH]
    $ORA1 =ORA:|scott|tiger
    $ORA2 =ORA:|system|manager
    $SSP =$ORA2
    [SERVICES_EXEC]
    component_1 = $ORA1:component_1